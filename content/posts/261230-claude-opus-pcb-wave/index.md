+++
title = 'Claude Opus 5.6으로 PCB에 그림을 그려봤습니다'
date = '2026-12-30T20:15:00+09:00'
draft = false
tags = ['Claude Opus 5.6', 'KiCad', 'PCB', 'CubicAI', 'Coco Viewer']
categories = ['EDA', 'AI']
description = 'Claude Opus 5.6으로 KiCad에서 PCB 배선으로 파도를 그리고, CubicAI Coco Viewer에서 앞뒷면의 연결을 확인해 봤습니다.'
[[resources]]
name = 'featured-image'
src = 'poster.jpg'
[[resources]]
name = 'featured-image-preview'
src = 'poster.jpg'
+++

PCB 배선으로 그림을 그려보면 어떨까 싶어서 Claude Opus 5.6에게 한번 시켜봤습니다.

KiCad에서 스크립트를 이용해서 배선을 하고, Via를 이용해서 앞면과 뒷면을 연결했습니다. 뒷면에는 회사 로고도 넣어봤구요.

앞면 배선 4,112개, 뒷면 배선 1,406개, Via 154개, Net 714개가 사용됐습니다.

나름 예쁘지 않나요? ㅎㅎ

<video controls playsinline preload="metadata" poster="poster.jpg" style="width:100%;height:auto" aria-label="KiCad에서 PCB 배선으로 파도를 그리고 CubicAI Coco Viewer로 확인하는 영상"><source src="pentacube-wave.mp4" type="video/mp4"></video>

영상 후반부에는 CubicAI Coco Viewer를 이용해서 설계 데이터를 열어보고, Net을 선택해서 3D로 앞면과 뒷면의 연결도 확인해 봤습니다.

회사 기념품으로 제작까지 해보고 싶긴 하네요. :)
