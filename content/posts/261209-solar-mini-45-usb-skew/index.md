+++
title = 'Solar Mini 4.5에 USB Skew를 물어봤습니다'
date = '2026-12-09T00:00:00+09:00'
draft = false
tags = ['Upstage', 'Solar Mini 4.5', 'CubicAI', 'PCB', 'USB', 'OpenRouter']
categories = ['AI', 'EDA']
description = 'Coco에 Solar Mini 4.5를 연결해 USB 배선 길이 차이를 조회하고 CAD 화면에서 경로를 확인했습니다.'

[[resources]]
name = 'featured-image'
src = 'coco-usb-skew.jpg'

[[resources]]
name = 'featured-image-preview'
src = 'coco-usb-skew.jpg'
+++

업스테이지가 새로 내놓은 Solar Mini 4.5를 OpenRouter로 Cubic AI Agent Coco에 연결해 봤습니다. PCB 도면을 열고 이렇게 물어봤어요.

“USB Skew를 구해 줄래?”

![Cubic AI Agent Coco에서 USB 배선 경로와 길이 차이를 확인한 화면](coco-usb-skew.jpg)

Coco의 PCB 조회 도구로 두 배선의 길이 차이(Skew)를 구하고, 해당 경로를 CAD 화면에도 보여주죠. 질문은 한 줄이지만, 이렇게 하려면 모델이 Coco의 작업 지침을 이해하고 조회 도구를 쓴 다음 뷰어에도 명령을 내려야 해요.

올 초에 작은 모델들을 써봤을 때보다 이런 작업을 꽤 잘하더라구요. 작은 모델이라 복잡한 추론에서는 좀 아쉽지만 그래도 도구를 쓰는 모습은 최근 써본 Qwen4와 느낌이 비슷했어요.

이번에 사용한 OpenRouter 서빙 환경에서는 응답도 아주 빨랐습니다. 마침 Upstage Console과 OpenRouter에서 [12월 15일(UTC)까지 이용 요금을 90% 할인](https://www.upstage.ai/blog/en/solar-mini-4-5)하고 있어서 다른 작업도 부담 없이 시켜볼 수 있습니다.

한국에서 만든 모델을 제가 쓰는 PCB 도구에 붙여봤는데, 이렇게 잘 동작하는 걸 보니 반갑네요.
