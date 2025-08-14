# Welcome to the stocks wiki!
## 🌟 핵심 전략 (Core Strategy)

본 시스템은 크게 2단계의 필터링을 통해 매수 대상을 선정합니다.

1.  **관심종목 선정 (What):** 과거 20년간의 데이터를 분석하여, 특정 장기 이동평균선(48, 60, 72개월) 아래로 하락했을 때 **높은 '회복 확률(승률)'**과 **낮은 '평균 추가 하락률(안전성)'**을 보인 우량주만을 '관심종목 유니버스'로 구성합니다.
2.  **매수 시점 포착 (When):** 선정된 관심종목이 장기 이평선 아래에 머물러 있다가, 월봉 차트에서 5개월 이동평균선이 골든크로스하는 추세 전환의 순간을 실시간으로 포착하여 매수 주문을 실행합니다.

---

## ⚙️ 파일별 상세 설명 (File Descriptions)

*   **`main.py` (지휘자):**
    `APScheduler`를 이용해 전체 시스템을 24시간 관리합니다. 매일 정해진 시간에 `finder_realtime.py`과 `trader.py`를 자동으로 실행하고 종료시키는 총사령관 역할을 합니다.

*   **`finder_realtime.py` (눈):**
    매일 장 마감 후 실행됩니다. 사전에 `finder_backtest.py`(미포함)를 통해 검증된 '전략 적합 종목' 리스트(`watchlist_base.json`) 중에서, '현재' 장기 이평선 아래에 위치한 종목만을 골라내어 그날의 최종 감시 목록인 `watchlist_today.json`을 생성합니다.

*   **`trader.py` (심장):**
    매일 장중에 실행됩니다. `watchlist_today.json`에 있는 종목들의 월봉 데이터를 실시간으로 조회하여 '5개월 이평선 골든크로스' 신호를 감시하고, 조건이 충족되면 `kiwoom_order.py`를 통해 자동으로 매수 주문을 실행합니다.

*   **`kiwoom_order.py` (손과 발):**
    키움증권 API에 실제 매수/매도 주문을 전송하는 함수가 정의되어 있습니다.

*   **`get_token.py` & `fn_ka10083.py` (지원팀):**
    API 접속을 위한 토큰 발급과 월봉 데이터 조회를 담당하는 유틸리티 모듈입니다.

*   **`config.json` (개인 정보):**
    **⚠️ 중요:** 이 파일은 민감한 개인 API 키 정보를 담고 있으므로, **git 관리 대상에서 반드시 제외해야 합니다 (`.gitignore`에 추가).** 다른 사용자를 위해 `config.json.example` 파일에 어떤 내용을 채워야 하는지 예시를 제공합니다.

    ```json
    {
      "mock": {
        "host": "https://mockapi.kiwoom.com",
        "app_key": "YOUR_MOCK_APP_KEY",
        "app_secret": "YOUR_MOCK_APP_SECRET"
      },
      "real": {
        "host": "https://api.kiwoom.com",
        "app_key": "YOUR_REAL_APP_KEY",
        "app_secret": "YOUR_REAL_APP_SECRET"
      }
    }
    ```

---

## 💡 Special Thanks To

Special thanks to my partner, **Gemini, an AI assistant from Google**, who helped conceptualize the ideas, validate numerous backtesting codes, and collaboratively solve complex problems throughout this project.