이 템플릿을 **Fork**하여 가져오신 경우, 매일 자정에 실행되는 자동화(스케줄러)가 작동하지 않을 수 있습니다. 

GitHub은 보안상의 이유로 **Fork된 리포지토리의 예약된 워크플로우를 기본적으로 비활성화(Disabled)** 상태로 두기 때문입니다. <br>
아래의 간단한 절차를 따라 Actions를 수동으로 켜주셔야 정상적으로 매일 자동 백업이 실행됩니다.

## 🛠 활성화 방법

1. 리포지토리 상단의 **`Actions`** 탭을 클릭합니다.
2. 처음 Actions 탭에 진입했다면 초록색 버튼인 **`I understand my workflows, go ahead and enable them`**을 클릭합니다.
3. 왼쪽 워크플로우 목록(사이드바)에서 **`Update Notion Log`**를 클릭합니다.
4. 화면 상단에 다음과 같은 노란색 경고 창이 떠 있는지 확인합니다:
   > ⚠️ *This scheduled workflow is disabled because scheduled workflows are disabled by default in forks.*
5. 해당 안내 문구 우측(또는 화면 중간)에 있는 **`Enable workflow`** 버튼을 클릭합니다.

🎉 **설정 완료!** 이제 설정하신 시간(기본 KST 00:05)마다 정상적으로 워크플로우가 실행되며 Notion의 글을 가져오게 됩니다. 바로 테스트해보고 싶으시다면 `Run workflow` 버튼을 눌러 수동으로 실행해 보실 수 있습니다.