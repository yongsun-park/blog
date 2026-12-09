+++
title = 'Fable 모델의 미감'
date = '2026-12-10T07:00:00+09:00'
draft = false
tags = ['Fable', 'Claude Desktop', 'CubicAI', 'PCB', 'DDR4']
categories = ['EDA', 'AI']
description = 'CubicAI Coco와 Claude Desktop으로 만든 DDR4 배선 보고서를 보며 느낀 Fable 모델의 미감.'

[[resources]]
name = 'featured-image'
src = 'ddr4-byte-groups.png'

[[resources]]
name = 'featured-image-preview'
src = 'ddr4-byte-groups.png'
+++

요즘 CubicAI Coco를 이용해서 PCB 설계 보고서 만드는 걸 취미처럼 하고 있는데요. Claude Desktop에 Coco CLI를 붙여서 보고서를 만들다 보면 Fable 모델의 미감에 종종 감탄하게 됩니다.

어디에 어떤 색을 쓰고, 뭘 얼마나 크게 보여줘야 하는지 참 잘 아는 것 같달까요? 아래 그림에서도 도면은 어둡게 두고 DDR4 배선만 네 가지 색으로 구분했어요. 캡처라 조금 아쉬운데, 실제 보고서에서는 흰 점이 DQS 배선을 따라 움직입니다.

![DDR4 배선 네 묶음을 색으로 구분하고 묶음별 DQS 길이를 표시한 PCB 보고서 화면](ddr4-byte-groups.png)

여러 회사의 모델을 써봤는데, 제 눈에는 Fable이 단연 돋보이네요. 비싸지만 않았어도 좋았을 텐데 ㅜㅜ

사내에서 Claude를 쓰실 수 있는 분들은 [CubicAI 홈페이지](https://cubicai.penta-cube.com)에서 Coco CLI를 받아 한번 써보세요. ‘PCB CAD 화면이 들어간 보고서를 이렇게도 만들 수 있구나’ 싶으실 것 같아요.
