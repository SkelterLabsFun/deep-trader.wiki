# Requirements

* Windows environments
* Python 3.7+ (**32bit**)
* pywin32
  * python third-party library
  * pip3 install pywin32
* 대신증권 계정
* 대신증권 HTS (CYBOS 5)
  * CYBOS 5를 통해 CYBOS Plus 를 실행시켰을 때만 정상적인 API 사용 가능.
  * 코드 레벨 로그인 기능은 지원하지 않으며, Cybos Plus 응용프로그램을 통해 로그인 함.

# Cybos wrapper api

* 간단한 gRPC 서버로 구성함.
* 각 gRPC message 별 추가 설명

```
# GetCandle: 차트 데이터 요청 API, 차트의 캔들 단위로 각 캔들의 세부 정보를 얻을 수 있음.

message GetCandleRequest{
  string code = 1; // 종목코드
  string cycle_type = 2; // 차트 구분 'D'-일, 'W'-주, 'M'-월, 'm'-분, 'T'-틱
  int32 cycle = 3; // 사이클 단위 (ex: 5분봉이면 5, 1주봉이면 1, 15틱씩이면 15)
  int32 count = 4; // 조회할 캔들 개수 (주의: 입력한 개수보다 적게 조회될 수 있음)
}

message CandleData{
  int32 date = 1; // 날짜: 20210928 - 2021년 9월 28일 의미함.
  int32 time = 2; // 시간: 935, 1525 - 9시 35분, 15시 25분 의미함.
  int32 open = 3; // 해당 캔들의 시가
  int32 high = 4; // 해당 캔들의 고가
  int32 low = 5; // 해당 캔들의 저가
  int32 close = 6; // 해당 캔들의 종가
  int32 volume = 7; // 해당 캔들의 거래량
}

message GetCandleResponse{
  string name = 1; // 종목의 이름
  repeated CandleData candle_data = 2; // 각 캔들 데이터의 리스트 형태
                                       // 최신 데이터의 인덱스가 0부터 시작함.
                                       // 요청한 개수보다 적게 조회될 수 있으며, 수는 일정하지 않음.
                                       // 조회되는 시점에 생성중인 캔들은 조회되지 않음.
                                       // ex: 1503에 5분 캔들 요청시 1500 까지만 조회됨.
}
```

```
# SubmitOrder: 주문 요청 API, 서버에 로그인된 계정에 매칭되는 계좌로 주문 시도.

message SubmitOrderRequest{
  string code = 1; // 종목코드
  string order_type = 2; // 'L'-매수, 'S'-매도
  int32 count = 3; // 주문 수량
  int32 price = 4; // 주문 단가, 0이면 시장가
}

message SubmitOrderResponse{
}
```