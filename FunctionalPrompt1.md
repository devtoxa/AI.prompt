
#### FunctionalPrompt

```
@topic {
    @piano
}
@content {
    @major @chord  @description
}
@render {
    @2d,
    @cartoon,
    @5s
}
@by {
    @mp4
}

@main {
    @by ( @topic, @content, @render)
}
```

<div>
개발자 입장에서 보면 이 구조는 자판기나 조립식 로봇에 재료를 넣고 버튼을 누르는 과정과 아주 비슷합니다. 악기 종류를 정하는 주제 상자와 담고 싶은 내용을 고르는 내용 상자, 화면 모양과 길이를 정하는 화면 상자가 각각 독립된 부품처럼 준비되어 있어서, 서로 꼬이지 않고 깔끔하게 넘겨줄 수 있습니다.

실행 시작 부분에서 이 부품들을 차례대로 조립해 하나의 기획안으로 뭉친 다음, 마지막에 영상 파일로 구워 내는 역할만 바깥쪽에 따로 떼어 두면 관리하기 훨씬 쉬워집니다. 이렇게 만들어 두면 중간에 그림체나 길이를 바꾸더라도 전체 구조를 다시 짤 필요 없이 해당 부품 하나만 갈아 끼우면 되므로 개발할 때 손이 훨씬 덜 갑니다.

다만 바깥쪽에서 영상 파일 형식을 지정하는 이름과 안쪽에서 부품들을 하나로 묶는 이름의 역할이 겹치지 않게 구분해 두는 것이 좋습니다. 이름만 명확하게 나누어 두면 코드를 읽거나 고칠 때 헷갈리지 않고 훨씬 자연스럽게 이어집니다.
</div>

<div>
From a developer's perspective, this structure is very similar to putting ingredients into a vending machine or an assembly robot and pressing a button. The topic box that sets the instrument, the content box that selects what to include, and the screen box that defines visual style and duration are each prepared as independent parts, allowing them to be passed along cleanly without getting tangled.

If you assemble these parts step by step at the start of execution into a single plan and separate out only the final step of baking it into a video file on the outside, maintenance becomes much easier. Built this way, even if you change the art style or length halfway through, you don't have to rewrite the entire structure—you just swap out that single part, saving a lot of development effort.

However, it is best to keep the outer name that specifies the video file format distinct from the inner name that groups the parts together so their roles don't overlap. Clearly separating the names prevents confusion when reading or modifying the code and makes everything flow much more naturally.
</div>