# 외국인을 위한 한식 이미지 인식 및 레시피 제공 서비스

한식 사진을 올리면 YOLOv8이 음식을 찾아 이름을 알려주고, 국문·영문 레시피를 함께 보여주는 서비스입니다.
6인 팀 프로젝트(2024.09 – 2024.10)에서 제가 맡은 **객체 탐지 모델의 학습·성능 개선**과 **Flask 서버 구현**을 정리한 저장소입니다.
전체 코드와 발표 자료는 팀 저장소 [FnFood/Food_classification](https://github.com/FnFood/Food_classification)에 있습니다.

<br>

## 결과 요약

| 단계 | 모델 | mAP50 | Recall | 노트북 |
|---|---|---|---|---|
| 원본 라벨 | YOLOv8n | 0.722 | 0.674 | [02](notebooks/02_yolov8n_original_labels.ipynb) |
| 재라벨링 (150 → 106종) | YOLOv8n | 0.906 | 0.852 | [03](notebooks/03_yolov8n_relabeled.ipynb) |
| 재라벨링 | YOLOv8m | 0.940 | 0.889 | [04](notebooks/04_yolov8m_relabeled.ipynb) |
| 재라벨링 · **최종** | **YOLOv8l** | **0.939** | **0.900** | [05](notebooks/05_yolov8l_relabeled_final.ipynb) |

<br>

## 1. 성능이 오르지 않던 원인을 데이터에서 찾기

공개 한식 이미지(AI Hub, 150종 약 15만 장)로 YOLOv8n을 학습한 결과 mAP50 0.722, Recall 0.674였습니다.
학습률 조정과 추가 학습을 시도했지만 오히려 0.45까지 떨어졌습니다 ([02](notebooks/02_yolov8n_original_labels.ipynb) 후반부).

예측 결과와 라벨을 함께 확인해 보니, **라벨 상자가 음식이 아니라 사진 전체를 감싸고 있었습니다.**
모델이 개별 음식이 아닌 사진 전체를 학습하고 있었던 것입니다.

| 재라벨링 전: 사진 전체에 상자 | 재라벨링 후: 음식마다 상자 |
|---|---|
| <img src="assets/labels_before.jpg" width="420"> | <img src="assets/labels_after.jpg" width="420"> |

원인이 모델 설정이 아니라 데이터에 있다고 판단해 Roboflow 재라벨링을 제안했고,
팀원들과 잘못된 이미지를 걸러내며 카테고리를 106종으로 정리했습니다(약 10만 장).
그 결과 같은 YOLOv8n에서 mAP50이 **0.722 → 0.906**으로 올랐습니다.

> 참고: [01](notebooks/01_yolov8n_label_id_error.ipynb)은 라벨 변환 과정에서 음식 번호가 모두 같은 값으로 저장됐던 실험입니다.
> mAP50이 0.853으로 높게 나왔지만, 모델이 모든 음식을 한 종류로 보고 있었기 때문이었습니다. 번호를 바로잡은 실험이 02입니다.

<br>

## 2. 최종 모델 선택: 수치가 비슷할 때는 직접 확인

| | YOLOv8m | YOLOv8l |
|---|---|---|
| mAP50 | **0.940** | 0.939 |
| 연산량 | 67.8 GFLOPs | 145.6 GFLOPs |
| 학습에 쓰지 않은 사진 | 일부 음식만 탐지 | 더 많은 음식 탐지, 예측 확률 높음 |

지표는 m이 0.1%p 높고 연산량도 절반이었지만, 한 사진에 여러 반찬이 함께 나오는 한식 상차림에서는
l이 음식을 더 많이 찾아냈습니다. 실제 사용 환경에 맞는 **YOLOv8l**을 최종 모델로 선택했습니다.

<br>

## 3. Flask 서버 ([web/](web))

```
사진 업로드 → /predict (YOLOv8l 추론) → 음식 이름·위치 JSON → 결과 화면 → 레시피(국문·영문)
```

- 사진 인식, 결과 화면, 레시피 조회를 각각 다른 주소로 나누어 처리
- 사진이 없거나 음식을 찾지 못하면 오류 메시지를 따로 반환
- 국문·영문 레시피를 같은 음식 번호로 연결하고, 조리 과정은 정규식으로 단계별 분리
- **클래스 이름 밀림 문제 해결**: 학습 설정 파일의 음식 순서가 바뀌어 17종의 이름이 한 칸씩 밀려 표시되는 문제를 발견했습니다.
  모델을 다시 학습하지 않고 서버에 대응표(`class_remap`)를 추가해 해결했습니다.

```bash
cd web
pip install flask ultralytics pandas openpyxl pillow
python server.py   # 학습된 가중치 yolol_best.pt 파일이 같은 폴더에 있어야 합니다
```

가중치 파일과 학습 데이터는 용량 문제로 포함하지 않았습니다.

<br>

## 구성

```
notebooks/   YOLOv8 학습·평가 노트북 (Google Colab A100)
web/         Flask 서버, 템플릿, 레시피 데이터
assets/      README 이미지
```

**사용 기술**: Python, YOLOv8 (Ultralytics), Roboflow, Flask, Pandas
**데이터**: [AI Hub 한국 이미지(음식)](https://aihub.or.kr/aihubdata/data/view.do?currMenu=115&topMenu=100&aihubDataSe=data&dataSetSn=79), 만개의 레시피
