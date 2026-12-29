# 각 폴더 별 실행 순서 

입력 프로그램 -> Slice -> 취약점 탐지

1. extract
해당 프로젝트 코드를 실행시켜 미리 RAG-DB를 구축해야 한다. 
Source/Sink 라인 번호를 알 수 없어 자동적으로 사례기반 검색을 사용하고자 할 경우 Source/Sink-DB를 구축해야 한다. 

현재는 Juliet Data를 이용하여 RAG-DB 및 Source/Sink-DB를 구축할 수 있다. 


Slicing을 위한 CPG를 Build한다.

2. slice 
프로그램을 Slice하여 LLM에게 질의 할 수 있도록 한다. 

Source/Sink 라인 번호를 아는 경우에는 
```
```

사례기반 검색을 사용할 경우
```
```

3. 취약점 탐지

취약점 탐지는 현재 Few-Shot LLM을 이용해서 취약점 탐지를 함. 
RAG DB를 사전에 구축해야 함. 


