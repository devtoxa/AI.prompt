```
@topic   { @piano }
@content { @major, @chord, @description }
@render  { @2d, @cartoon, @5s }
@output  { @mp4 }

@main {
    [@topic, @content, @render] -> @output 
}
```

<pre style="background-color:black; color:white;">
입력 스펙:
  topic   = piano
  content = major, chord (C major: C4 - E4 - G4), description ("도-미-솔 3화음")
  render  = 2d, cartoon, 5s
  output  = mp4

타임라인(5.0s):
  0.0s ~ 3.0s : 2D 카툰 피아노 건반 위 C4, E4, G4 키 하이라이트 + "C Major" 코드 배지 표시
  3.0s ~ 5.0s : "장3도 + 단3도 쌓기 = 밝고 안정적인 메이저 코드" 한 줄 설명 자막 강조
</pre>