# YouTube to Discord Automation

A self-hosted Python project for the 24/7 Linux VPS `goru`. No YouTube API key or paid AI service is required.

## Architecture

YouTube RSS → Python notifier (every 5 minutes) → Discord webhook.

Hourly systemd timer → RSS inactivity check → yt-dlp popularity ranking → Discord webhook. A separate manual command runs instant recommendations without waiting.

| Channel | Channel ID |
|---|---|
| [Your Channel](https://www.youtube.com/@yourchanel) | UC2285rAoOg0LIewrewP8gbniACEMtw |
| [YourChannel](https://www.youtube.com/@yourchanenl) | UCewiDuuKNDuerwwrD6FKt5Lhw |

## 1. Prerequisites

Linux with systemd, Python 3, internet access, an authorized Discord incoming webhook, and optionally Node.js for yt-dlp. Commands assume a root shell on Debian/Ubuntu. Do not expose webhook tokens in screenshots, Git or Google Docs.

```bash
apt update
apt install -y python3 python3-venv ca-certificates curl
mkdir -p /opt/youtube-discord
python3 -m venv /opt/youtube-discord/venv
/opt/youtube-discord/venv/bin/pip install -U 'yt-dlp[default]'
command -v node
```

Node was already installed at `/usr/local/bin/node` on goru. FFmpeg is not needed for metadata-only extraction.

## 2. Discord webhook

Ask a server administrator to create an incoming webhook in the target channel (Edit Channel → Integrations → Webhooks). Copy its URL privately. Create the environment file:

```bash
install -m 600 /dev/null /etc/youtube-discord.env
nano /etc/youtube-discord.env
```

For a fresh installation only; do not truncate an existing working environment file. Add `DISCORD_WEBHOOK=https://discord.com/api/webhooks/ID/TOKEN` using the real URL locally. Rotate any previously exposed token.

## 3. New upload notifier

Save the following as `/opt/youtube-discord/notifier.py`. It preserves the existing channel-ID-to-video-ID-list state format, sends plain message links, and extracts a short overview from the creator description (not AI analysis).

```python
import os, json, time, re
import urllib.request
import xml.etree.ElementTree as ET
from pathlib import Path
from datetime import datetime, timezone, timedelta

CHANNELS = {
    'Your_channel': 'UC2285rAoOg0LIewrewP8gbniACEMtw',
    'Your_channel': 'UCewiDuuKNDuerwwrD6FKt5Lhw',
}
NS = {'a': 'http://www.w3.org/2005/Atom',
      'yt': 'http://www.youtube.com/xml/schemas/2015',
      'media': 'http://search.yahoo.com/mrss/'}
STATE = Path('/var/lib/youtube-discord/seen.json')
IST = timezone(timedelta(hours=5, minutes=30))

def feed(channel_id):
    url = 'https://www.youtube.com/feeds/videos.xml?channel_id=' + channel_id
    with urllib.request.urlopen(url, timeout=30) as r:
        root = ET.fromstring(r.read())
    return [dict(id=e.findtext('yt:videoId', namespaces=NS),
                 title=e.findtext('a:title', namespaces=NS),
                 published=e.findtext('a:published', namespaces=NS),
                 description=e.findtext('media:group/media:description',
                                        default='', namespaces=NS))
            for e in root.findall('a:entry', NS)]

def send(message):
    req = urllib.request.Request(os.environ['DISCORD_WEBHOOK'],
        data=json.dumps({'content': message, 'allowed_mentions': {'parse': []}}).encode(),
        headers={'Content-Type': 'application/json', 'User-Agent': 'YouTubeNotifier/2.0'})
    with urllib.request.urlopen(req, timeout=30) as r:
        print('Discord HTTP status:', r.status, flush=True)

def save(path, data):
    tmp = path.with_suffix('.tmp')
    tmp.write_text(json.dumps(data, indent=2))
    tmp.replace(path)

def overview(description):
    text = re.sub(r'https?://\S+|(?<!\w)#\w+', '', description or '')
    return ' '.join(text.split())[:650] or 'See video for details.'

def check():
    seen = json.loads(STATE.read_text()) if STATE.exists() else {}
    for name, cid in CHANNELS.items():
        try:
            videos = [v for v in feed(cid) if v['id'] and v['title']]
            if not videos:
                continue
            if cid not in seen:
                seen[cid] = [v['id'] for v in videos]
                save(STATE, seen)
                continue
            for v in reversed(videos):
                if v['id'] in seen[cid]:
                    continue
                date = datetime.fromisoformat(v['published'].replace('Z', '+00:00')).astimezone(IST)
                send(f"🚨 **NEW VIDEO — {name}**\n\n{v['title'][:300]}\n"
                     f"Published: {date:%d %B %Y | %I:%M %p IST}\n\n"
                     f"Overview: {overview(v['description'])}\n\n"
                     f"https://www.youtube.com/watch?v={v['id']}")
                seen[cid].append(v['id'])
                save(STATE, seen)
            print('Checked:', name, flush=True)
        except Exception as e:
            print('Check failed:', name, type(e).__name__, flush=True)

if __name__ == '__main__':
    while True:
        check()
        time.sleep(300)
```

## 4. Persistent upload service

Save as `/etc/systemd/system/youtube-discord.service`:

```ini
[Unit]
Description=YouTube upload notifier
After=network-online.target
Wants=network-online.target
[Service]
Type=simple
DynamicUser=yes
StateDirectory=youtube-discord
EnvironmentFile=/etc/youtube-discord.env
ExecStart=/usr/bin/python3 /opt/youtube-discord/notifier.py
Restart=always
RestartSec=10
ProtectSystem=strict
ProtectHome=yes
PrivateTmp=yes
NoNewPrivileges=yes
[Install]
WantedBy=multi-user.target
```

```bash
python3 -m py_compile /opt/youtube-discord/notifier.py
systemctl daemon-reload
systemctl enable --now youtube-discord.service
systemctl restart youtube-discord.service
```

First run records existing uploads without reposting them. Later runs post only unseen IDs. Do not delete the state file when upgrading.

## 5. Recommendations (automatic and instant)

Save as `/opt/youtube-discord/recommend.py`. This consolidated reference version uses the same direct-link format for both modes, a 90-day age limit, highest available views among up to 50 recent uploads per channel, and shared recommendation history. It is a proposed improvement over the earlier separate scripts, not a verified deployment. Back up existing scripts before replacing them.

```python
import argparse, fcntl, json, time, shutil
from datetime import datetime, timezone, timedelta
from pathlib import Path
from yt_dlp import YoutubeDL
from notifier import CHANNELS, feed, send, save, overview

BASE = Path('/opt/youtube-discord')
STATE = BASE / 'recommendation_state.json'
HANDLES = {'VIEH Group': 'VIEHGROUP', 'CyberAurCoffee': 'cyberaurcoffee'}
DAY = 86400

def best(name, posted):
    now = datetime.now(timezone.utc).date()
    opts = {'quiet': True, 'skip_download': True, 'ignoreerrors': True,
            'extract_flat': True, 'playlistend': 50, 'socket_timeout': 30}
    node = shutil.which('node')
    if node:
        opts['js_runtimes'] = {'node': {'path': node}}
    with YoutubeDL(opts) as y:
        result = y.extract_info('https://www.youtube.com/@' + HANDLES[name] + '/videos', download=False)
    candidates = [v for v in (result or {}).get('entries', [])
                  if v and v.get('id') and v['id'] not in posted
                  and v.get('view_count') is not None]
    candidates.sort(key=lambda v: v['view_count'], reverse=True)
    with YoutubeDL(dict(opts, extract_flat=False, ignore_no_formats_error=True, format='b')) as y:
        for v in candidates:
            d = y.extract_info('https://www.youtube.com/watch?v=' + v['id'], download=False)
            if not d or not d.get('upload_date'):
                continue
            date = datetime.strptime(d['upload_date'], '%Y%m%d').date()
            if now - timedelta(days=90) <= date < now and d.get('live_status') not in ('is_live', 'is_upcoming'):
                return d

def main(instant):
    state = json.loads(STATE.read_text()) if STATE.exists() else {'posted': [], 'last_post': 0, 'next_channel': 0}
    names = list(CHANNELS)
    if not instant:
        if time.time() - state['last_post'] < DAY:
            print('Daily recommendation already posted.'); return
        for cid in CHANNELS.values():
            videos = feed(cid)
            if not videos:
                raise RuntimeError('Empty feed; retry later')
            if any(time.time() - datetime.fromisoformat(v['published'].replace('Z', '+00:00')).timestamp() < DAY for v in videos):
                print('Recent upload detected. Skipping recommendation.'); return
    start = state['next_channel'] % len(names)
    for offset in range(len(names)):
        index = (start + offset) % len(names)
        name = names[index]
        video = best(name, state['posted'])
        if not video:
            print('No eligible video:', name); continue
        date = datetime.strptime(video['upload_date'], '%Y%m%d')
        send(f"🏆 **Recommended from {name}**\n\n{video['title'][:300]}\n"
             f"Published: {date:%d %B %Y}\nViews: {video.get('view_count') or 0:,}\n\n"
             f"{overview(video.get('description'))}\n\nhttps://www.youtube.com/watch?v={video['id']}")
        state['posted'].append(video['id'])
        state['last_post'] = time.time()
        state['next_channel'] = (index + 1) % len(names)
        save(STATE, state)
        if not instant:
            break

if __name__ == '__main__':
    p = argparse.ArgumentParser()
    p.add_argument('--instant', action='store_true')
    args = p.parse_args()
    with open(BASE / 'recommend.lock', 'a') as lock:
        fcntl.flock(lock, fcntl.LOCK_EX)
        main(args.instant)
```

## 6. Recommendation scheduling

`/etc/systemd/system/youtube-recommend.service`:

```ini
[Unit]
Description=YouTube recommendations
After=network-online.target
Wants=network-online.target
[Service]
Type=oneshot
EnvironmentFile=/etc/youtube-discord.env
ExecStart=/opt/youtube-discord/venv/bin/python /opt/youtube-discord/recommend.py
TimeoutStartSec=300
NoNewPrivileges=yes
PrivateTmp=yes
ProtectHome=yes
ProtectSystem=strict
ReadWritePaths=/opt/youtube-discord
UMask=0077
```

`/etc/systemd/system/youtube-recommend.timer`:

```ini
[Unit]
Description=Hourly recommendation check
[Timer]
OnCalendar=hourly
Persistent=true
Unit=youtube-recommend.service
[Install]
WantedBy=timers.target
```

```bash
/opt/youtube-discord/venv/bin/python -m py_compile /opt/youtube-discord/recommend.py
systemctl daemon-reload
systemctl enable --now youtube-recommend.timer
```

## 7. Instant recommendation test

After installing the consolidated reference script, run:

```bash
( set -a; source /etc/youtube-discord.env; set +a
  /opt/youtube-discord/venv/bin/python /opt/youtube-discord/recommend.py --instant )
```

This intentionally sends up to one recommendation per channel immediately, ignoring the inactivity rule. It records history and resets the daily recommendation clock. The previous standalone `instant_recommend.py` may still exist; do not run both tests unnecessarily. HTTP 204 indicates Discord accepted the message. Check the channel for the actual clickable URL.

## 8. Operations and troubleshooting

```bash
systemctl is-active youtube-discord
systemctl is-enabled youtube-discord
systemctl list-timers youtube-recommend.timer --no-pager
journalctl -u youtube-discord -n 30 --no-pager
journalctl -u youtube-recommend.service -n 30 --no-pager
```

A oneshot recommendation service is normally inactive between runs. Recent upload detected is expected, not a failure. If only a heading appears in Discord, use plain message content instead of relying on embeds. If yt-dlp fails, update it in the virtual environment and check Node availability; metadata extraction may still fail due to YouTube restrictions. Never print the webhook token in logs. Systemd continues running after SSH disconnect and reboot.

## 9. Verification and limitations

On 4 December 2026, remote diagnostics confirmed the original upload service was active, the recommendation timer enabled and active, and the inactivity check exited successfully. The user reported receiving instant recommendation headings, but the links were missing from embeds. A plain-text fix was supplied; its delivery and the upgraded upload notifier have not been confirmed. The consolidated scripts in this README are reference code, not a claim that the VPS has been changed.

The RSS feed is finite; extended downtime can miss uploads. Ranking is limited to available metadata for 50 videos per channel, not a guaranteed channel-wide ranking. Descriptions are excerpts, not verified summaries of video content. A crash after Discord accepts a message but before state is saved can cause a duplicate. The recommendation service runs as root with filesystem restrictions; a dedicated service account is a future hardening improvement. Existing recommendation history from older standalone scripts may need manual migration. Keep backups and do not delete existing state.

# Jai Shri Ram 
