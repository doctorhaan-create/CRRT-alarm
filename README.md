# CRRT 알람 훈련

**플레이 링크: https://doctorhaan-create.github.io/CRRT-alarm/** (휴대폰에서도 바로 열림)

CRRT(지속적 신대체요법) 회로 압력을 읽고 알람 원인과 첫 조치를 고르는 교육용 시뮬레이터입니다. 병상 증례 8개로 구성되어 있습니다.

1. Access 음압 과다 (카테터 유입 장애)
2. Return 압력 높음 (필터 하류 폐쇄)
3. 필터 응고 (압력강하 ΔP 상승)
4. TMP 높음 (막 오염, fouling)
5. Return 압력 하강 (라인 분리)
6. 혈액 내 공기 감지
7. Blood leak 감지 (막 파열)
8. Citrate 축적 (total/iCa 비 상승)

각 증례는 회로도와 압력값(P access, P filter, P effluent, P return, TMP, ΔP)을 보여 주고, 원인과 첫 조치를 차례로 묻습니다. 선택지마다 해설이 있고, 페이지 아래에 용어 설명이 있습니다.

## 사용

`index.html` 파일 하나로 동작합니다. 브라우저에서 바로 열거나 GitHub Pages 링크로 휴대폰에서 플레이할 수 있습니다. 설치나 빌드는 필요 없습니다.

## 주의

교육용 도구입니다. 압력 수치는 Qb 150 mL/min의 일반적인 펌프 구동 CVVH/CVVHDF 회로를 가정한 예시입니다. 알람 한계값, 용어, 혈액 반환 규칙은 기기마다 다르므로 해당 기기의 사용설명서(IFU)와 기관 CRRT 프로토콜을 따르세요.

## 트러블슈팅 시뮬레이터 (실시간)

`troubleshooter.html` — 시간이 흐르며 환자 상태가 나빠지는 실시간 시뮬레이터입니다. 증례 10개, 항응고는 Futhan(nafamostat)·Heparin 기준이며 용어를 누르면 설명 팝업이 뜹니다. 휴대폰 화면에 맞춰져 있습니다.
