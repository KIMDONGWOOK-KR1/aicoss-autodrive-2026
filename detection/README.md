# detection: 객체 인식 모델

Pickup zone과 Delivery zone 표지를 인식하는 모델을 만든다. 이미지 수집, 라벨링, 학습이 이 폴더의 범위다.

## 제조사 예제의 흐름

[04. Object Detect](https://github.com/hanback-lab/Autocar3G/tree/main/04.%20Object%20Detect) 기준이다. 대회 교육이 이 방식과 다를 수 있다.

- 모델은 YOLOv8n(ultralytics)이다.
- 클래스당 최소 150~200장을 모으고, 학습용과 검증용을 8:2로 나눈다.
- 라벨링 도구는 Yolo Label이다.
- 배경, 각도, 거리, 조명을 다양하게 찍는다.

학습 명령 예:

```bash
yolo detect train model=yolov8n.pt data=data.yaml epochs=100 imgsz=640 batch=16
```

## 대회 전 할 일

- [ ] 제조사 저장소의 `04. Object Detect` 문서 읽기
- [ ] Yolo Label을 받아 실행해 보기
- [ ] 아무 이미지로나 YOLOv8n 학습을 Colab에서 끝까지 한 번 돌려 보기 (데이터 폴더 구조, `data.yaml`, 학습, `best.pt` 받기)
- [ ] 학습 노트북을 `notebooks/`에 두기

## 통합 코드와 맞출 것

`integration/`에서 객체 인식 모델을 불러 쓴다. 아래 두 가지는 통합 담당자와 함께 정한다.

- 클래스 이름과 순서 (예: pickup, delivery). 표지 종류는 1일차에 공개되면 확정한다.
- 모델 파일 형식과 파일 이름
