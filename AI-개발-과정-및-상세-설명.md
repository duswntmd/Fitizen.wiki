<br>
<br>
<br>
<br>

---

# 🔧 **파이썬 서버와 스프링 서버 연동 시 422 에러 해결 과정**

### 상황 (Situation)
```python
422 Unprocessable Entity : 이 응답은 서버가 요청을 이해하고 요청 문법도 올바르지만, 요청된 지시를 따를 수 없음을 나타냄.
```
### 원인 (Reason)
> 가설: json 형식에서  ' '  대신 "" 
> 타입 불일치 :요청된 데이터의 타입이 서버에서 기대하는 타입과 맞지 않음
> 병합 과정에서 버전 불일치
** 위의 원인들 중 어느 것도 해당되지 않았다 **

<br>

> 파이썬 코드 병합 과정에서 코드가 길어져 가독성이 떨어졌고, 이를 해결하기 위해 함수를 외부에 두고 불러오는 방식으로 모듈화하려고 시도했던점
> 하지만, 모듈화는 코드 재사용을 위한 접근 방식이었으며, 이 방식 자체가 잘못된 접근이었음을 알게 되었다. 파이썬 코드를 재사용을 하지 않는다는점

### 해결 (Solution)

> chatFunction.py 를 외부에서 불러오지 말고  함수들을 AI 서버코드내에 선언하였다. 

<sub>작성자: 정재호, 연주승</sub>

---






## Fitizen Python Code
아래 링크를 통해 Fitizen Python Code을 다운로드할 수 있습니다:

- [FitizenPosturalAnalysis.ipynb 다운로드](https://github.com/duswntmd/Fitizen/tree/main/python/FitizenPosturalAnalysis.ipynb)