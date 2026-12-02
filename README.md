# 충북대학교 데이터구조

## 12주차 그래프 기초

방향과 가중치를 가진 그래프를 모델링하고, 인접 행렬과 딕셔너리 기반 인접 리스트를 구현한다. 두 표현 사이의 변환과 정점 차수 계산을 검증하고 희소·밀집 그래프에서 조회, 이웃 열거 및 메모리 사용량을 비교한다.

| 파일 | 내용 |
|---|---|
| `.gitignore` | 로컬 실행 환경과 임시 파일 제외 |
| [Week12/DS_12_completed.ipynb](Week12/DS_12_completed.ipynb) | 그래프 구현, 자동 테스트, 실험 코드와 출력 |
| [Week12/Week12_Analysis_KO.md](Week12/Week12_Analysis_KO.md) | 손 추적 풀이, 실험 환경과 결과, 복잡도 분석, 퀴즈 풀이 |

`GraphBase`는 정점 번호를 검증한다. `MatrixGraph`와 `ListGraph`는 `add_edge`, `remove_edge`, `has_edge`, `weight`, `neighbors`, `edge_count`를 제공한다. `convert_graph`는 새 그래프를 만들며 `degree`는 무방향 차수 또는 방향 그래프의 (진입차수, 진출차수)를 반환한다.

## 실행과 테스트

1. Python 3.8 이상이 설치된 Jupyter 환경에서 노트북을 열거나 Google Colab의 **파일 → 노트 업로드**로 연다. 실습 코드는 Python 표준 라이브러리만 사용한다.
2. 새 Python 커널에서 **모두 실행**을 선택한다. 기본·경계·무작위 대조, 표현 변환·차수, 추가 경계 조건 검사에 통과 메시지가 출력되는지 확인한다.
3. 마지막 코드 셀에서 조회·열거 중앙값과 메모리 출력이 생성된다. 표에 사용한 실행 환경과 해석은 분석 문서에 있다.
