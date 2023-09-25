## Get Stock Price Data

한국투자증권 트레이딩 서비스 Open API와 Airflow를 이용하여 주가 데이터를 가져 옵니다.

### 1. KIS Developers 소개

[KIS Developers](https://apiportal.koreainvestment.com/intro) 는 한국투자증권 트레이딩 서비스 Open API 입니다.
- 국내주식주문, 국내주식시세, 해외주식주문, 해외주식현재가 등을 확인할 수 있습니다.
- 다른 증권사 API 와 다르게 OS를 가리지 않고 Rest API 를 이용하여 제공하기 때문에 MAC 유저도 별도의 환경을 구성하지 않고 작업을 할 수 있습니다.
- 다른 증권사와 다르게 파이썬을 이용하여 API를 이용할 수 있으므로 C+ 등이 익숙하지 않을 경우 유용하게 사용할 수 있습니다.
- Github : https://github.com/koreainvestment/open-trading-api

### 2. 사전 준비
KIS Developers 서비스 신청을 위해서는 2가지 사전 준비물이 필요합니다. 
1. 한국투자증권 계좌 개설
2. 한국투자증권 ID 등록

자세한 과정은 [한국투자증권 - KIS Developers 서비스](https://github.com/koreainvestment/open-trading-api) 를 참고하시기 바랍니다.
- 실전투자를 하는 경우와 모의투자를 해야 하는 경우 신청하는 방식이 다르므로 참고하시기 바랍니다.
- 다른 금융 기관에서 20일 이전에 계좌 개설을 한 경우 20일이 지나야 계좌 개설이 가능합니다.
- [파이썬으로 배우는 오픈API 트레이딩 초급 예제](https://wikidocs.net/book/7559) 책을 참고해도 좋습니다.

### 3. 계좌 개설, ID 등록 이후
서비스 연결을 위한 `보안인증키(토큰)` 와 `해쉬키` 를 발급
- 발급과 관련된 내용은 https://wikidocs.net/159328 를 참고하시기 바랍니다.
- App key, Secret Key 는 `2. 사전 준비` 단계에서 진행이 되었어야 합니다.

이후 시세를 조회하거나, 과거 데이터를 가져오는 등의 작업을 진행할 수 있습니다.

#### 3.1 기타 - 토큰과 해쉬키 만료
- 2023-08-02 기준, 한국투자증권에서 제공하는 API 내 토큰과 해시키는 만료 기한이 24시간입니다.
- 그렇기 때문에 24시간이 지날 경우 갱신을 해줘야 합니다.
- 한국투자증권에 문의한 결과 토큰이 유효한지 여부에 대한 API는 제공을 하고 있지 않고 만료 기한만 확인할 수 있으므로, 마음 편하게 재발급이 낫습니다.
- 참고 문서 : F&Q - 접근토큰발급 API(/oauth2/tokenP) 재호출 관련 안내

### 4. 무엇을 할 수 있을까?
서비스 API 에서 제공하는 것을 살펴보면, 실전 투자, 모의 투자, 시세 조회 등을 할 수 있습니다. 현재도 개발중인 API 이므로 완벽하지는 않지만, 적절한 보완책이 있다면 유용하게 사용할 수 있습니다. 아래는 하나의 예시 입니다.

**API + Airflow 를 이용하여 주식 데이터 가져오기**
1. API 와 Airflow 를 이용하여 원하는 종목의 데이터를 가져오는 코드를 작성
2. 지정된 시간에 맞춰 데이터를 가져오고 CSV 로 저장
3. Amazon S3에 업로드
4. S3 + Amazon Athena + AWS Glue 를 이용하여 테이블 및 데이터 조회
5. BI tool 을 이용하여 데이터 시각화 및 분석 진행

위의 과정을 통해 만든 대시보드 샘플 이미지는 아래와 같습니다.

![image](https://github.com/timetobye/Get-Stock-Price-Data/blob/main/img/Grafana%20Sample%20Image.png)

이 외에도 여러가지를 조합하면 나만의 대시보드를 구성할 수 있습니다.

About Grafana
- Grafana 를 이용하는 이유 : 2023-09 기준, Open Source 대시보드 중에서 Candle 을 제공하는 것은 Grafana 밖에 없는 것으로 조사 되었습니다.

### 5. 기타 사항 - Don't forget

![image](https://github.com/timetobye/Get-Stock-Price-Data/blob/main/img/we_don't_know_inflation.png)

key
- 10y-2y : 2y - stable or show modest increases, 10y - sharp rise
- now : 10y - 2y < 0, future : 10y - 2y >=0, 
- multiple : Go up? or Go Down? Is BigTech's and S&P500 multiple reasonable?
- Earnings : Go up? or Go Down? AI -> time -> Earnings up?
- expected return : S&P500 vs 10y -> 1/PE vs 10y
- Risk, Risk, Risk - Manage my risk
- High dividend stocks like banks, Oil, or....? commodity ETF?
- Books : Big Debt Crises - Ray Dalio
- Which companies are making money?