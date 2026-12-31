---
title: "{{ replaceRE `^\d{4}-\d{2}-\d{2}-` "" .File.ContentBaseName | humanize | title }}"
author: lpuerto
date: {{ now.UTC.Format "2006-01-02 15:04:05" }}
categories: []
description: 
image: 
image-fp: 
---
