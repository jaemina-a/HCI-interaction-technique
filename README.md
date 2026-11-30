# SlingScroll · HCI interaction technique

SlingScroll은 당기는 동안 도착 위치를 미리 보고, 놓아서 지도를 이동하는 기법입니다. 현재 **v2 그리드월드 실험**에서 Flick·2축 Scrubber와 비교합니다.

- [v2 참가자 실험](https://scroll-lab-hci-jaemin.aicore2-unist.chatgpt.site/world.html): 등록 → 세 지도 연습과 Sling 감도 3종 체험·선택 → 기법당 5회, 총 15회 → 만족도 설문.
- [연구자 결과·CSV](https://scroll-lab-hci-jaemin.aicore2-unist.chatgpt.site/research): v1 세계지도와 v2 그리드월드 기록을 버전별로 확인.
- [v2 설계·분석 방법](evaluation-v2.md) · [기존 v1 세계지도 실험 설계](evaluation.md)
- [실행·저장·배포 안내](scroll-lab/README.md)

v2의 다섯 목표는 시작 화면에서 가로·세로 양쪽으로 멀리 떨어진 빨간 칸입니다. 목표 좌표 `(열, 행)`를 보고 찾으며, Sling은 미리보기에 예상 도착 좌표를 표시합니다. 참가자가 선택한 감도 한 가지만 본 실험에 사용합니다. **기존 v1 데이터는 보존**하고 새 기록과 분리해 저장합니다.
