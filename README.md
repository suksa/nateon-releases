# nateon-releases

NateOn Pro 데스크톱 앱의 **자동업데이트(Sparkle) 피드 + 바이너리** 호스팅 전용 공개 저장소.

- 피드: [`appcast.xml`](appcast.xml) (raw URL 을 앱이 폴링)
- 바이너리: 각 버전은 GitHub **Releases** 자산으로 업로드(공개 다운로드).
- 서명: 업데이트는 EdDSA 로 서명되고, 앱 Info.plist 의 `SUPublicEDKey` 로 검증된다.
