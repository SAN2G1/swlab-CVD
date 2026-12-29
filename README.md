# 통합 프레임워크 

- 입력 : 분석 대상 프로그램, *Source/Sink 라인번호 
- 출력 : 취약 여부 

## Slice
- 라인 (위치를 아는경우)  
- node (검색으로)

## Vul Detec
- RAG few-shot 질의

## DB
- RAG DB
- Source/Sink DB

## Extract
- DB 구축

------

# 평가 

## Extract
- juliet 정답지 


## 평가 실행용 스크립트 


--- 


```
swlab-CVD/
├── src/
│   ├── slice/                      # 입력으로 들어온 프로그램으로부터 Slice 추출 
│   │
│   ├── vul_detect/                 # LLM을 이용한 Few-Shot 질의 -> 입력 파일 / 결과
│   │
│   ├── db/                         # RAG DB, Source/Sink DB 검색 방법
│   │
│   └── extract/                    # DB 구축방법
│
├── data/
│   └── db/
│       ├── rag/                        # RAG DB 저장
│       └── source_sink/                # Source/Sink DB 저장
│
├── evaluation/
│   ├── extract/                        # 데이터 종속적인 정답지 구축
│   │
│   ├── ground_truth/
│   │
│   ├── scripts/
│   │
│   └── results/                        # 평가 결과
│
├── .gitignore
└── README.md
```

