# Lyrics Interactive Wallpaper

Real-time synced lyrics as animated motion graphics on your Windows desktop wallpaper.

지금 듣는 노래의 가사를 윈도우 배경화면에 실시간 모션그래픽으로 띄워주는 프로그램입니다.

> **Status:** Early development. There is no release yet, and the design below may change.
>
> **개발 초기 단계**입니다. 아직 배포 버전이 없으며, 아래 내용은 바뀔 수 있습니다.

## How it works

1. **Detect the song.** Windows media sessions (GSMTC, `GlobalSystemMediaTransportControlsSessionManager`) provide the title, artist, playback state and position. No music service login or API key is needed.
2. **Find the lyrics.** Time-synced lyrics are looked up on [LRCLIB](https://lrclib.net) by title, artist and duration.
3. **Animate.** Each line is matched to the playback position and drawn as motion graphics on the desktop wallpaper.

It is designed to work with any media player that reports its playback to Windows, including the Spotify desktop app.

## 작동 방식

1. **곡 인식:** 윈도우 미디어 세션(GSMTC)에서 제목, 아티스트, 재생 상태와 위치를 읽습니다. 음악 서비스 로그인이나 API 키가 필요 없습니다.
2. **가사 검색:** 제목, 아티스트, 곡 길이로 [LRCLIB](https://lrclib.net)에서 싱크 가사를 찾습니다.
3. **모션그래픽:** 재생 위치에 맞는 가사를 배경화면에 애니메이션으로 표시합니다.

스포티파이 데스크톱 앱을 비롯해, 재생 정보를 윈도우에 전달하는 플레이어에서 작동하도록 만들고 있습니다.

## Disclaimer

This project is not affiliated with or endorsed by Spotify, LRCLIB or any other music service. All trademarks belong to their respective owners.

Lyrics are fetched from third-party sources and belong to their respective copyright holders. This repository does not contain any lyrics.

이 프로젝트는 Spotify, LRCLIB 및 기타 음악 서비스와 제휴 관계가 없으며, 이들의 보증을 받지 않았습니다. 가사는 외부 서비스에서 가져오며, 저작권은 각 권리자에게 있습니다.

## License

The source code is released under the [MIT License](LICENSE). The license does not cover lyrics or other third-party content.
