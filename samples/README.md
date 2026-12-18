# 피아노 샘플 (Piano samples)

실제 어쿠스틱 그랜드 피아노 소리용 샘플입니다.

- **음원**: Salamander Grand Piano V3 — Author: Alexander Holm
- **라이선스**: [Creative Commons Attribution 3.0 Unported (CC BY 3.0)](https://creativecommons.org/licenses/by/3.0/)
- **원본**: <https://github.com/sfzinstruments/SalamanderGrandPiano> (`Samples/*v8.flac`, 48kHz/24bit 녹음 중 v8 벨로시티 레이어)
- **가공**: 44.1kHz 스테레오, 앞부분 3ms 트림, 끝 1.2초 페이드아웃, 128kbps MP3(`libmp3lame`)로 인코딩

파일은 단3도 간격 18개(`c2` … `ds6`, MIDI 36–87)이며, 앱은 각 건반(B1–E6)에 가장 가까운 샘플을 `playbackRate`로 최대 ±1.5반음까지 옮겨 재생합니다.
