---
layout: post
title: "Mittelhochdeutsch taggen mit Frontier-LLMs (in Überarbeitung)"
author: "Christian Steiner"
date: 2026-12-18
published: true

citation:
  type: "blog-post"
  container-title: "Digital Humanities Craft"
  URL: "https://dhcraft.org/excellence/blog/MHD-POS-Benchmark"
  language: "de"
  abstract: "Dieser Beitrag wird derzeit auf Basis neuer, bereinigter Benchmark-Läufe überarbeitet und erscheint in Kürze wieder vollständig unter dieser Adresse."

dublin_core:
  creator: "Christian Steiner"
  publisher: "Digital Humanities Craft"
  subject: ["Applied Generative AI", "LLM", "Digital Humanities", "Middle High German", "POS Tagging", "Benchmarking"]
  description: "Dieser Beitrag wird derzeit auf Basis neuer Benchmark-Läufe überarbeitet."
  type: "Blogpost"
  format: "text/html"
  rights: "CC BY 4.0"
  language: "de"

coins_data:
  rft_type: "blogPost"

website_title: "Digital Humanities Craft"
website_type: "Blog"
short_title: "Mittelhochdeutsch taggen mit Frontier-LLMs (in Überarbeitung)"
abstract: "Dieser Beitrag wird derzeit auf Basis neuer, bereinigter Benchmark-Läufe überarbeitet und erscheint in Kürze wieder vollständig unter dieser Adresse."

schema_type: "BlogPosting"
keywords: ["Applied Generative AI", "LLM", "Digital Humanities", "Mittelhochdeutsch", "POS-Tagging", "Benchmark", "ReM", "MHDBDB"]
---

Dieser Beitrag wird gerade auf Basis neuer Benchmark-Läufe überarbeitet. Bei der methodischen Nachprüfung sind zwei Punkte aufgefallen, die ich erst sauber im Code beheben und neu messen möchte, bevor die finale Auswertung hier wieder erscheint: Der CorA-XML-Parser übergab bei rund 3 % der Wörter, die über einen Zeilenumbruch laufen, nur den Wortanfang, und zwei der drei getesteten Coding-CLIs luden trotz leerem Arbeitsverzeichnis noch globale Benutzer-Anweisungen nach.

Die bereinigten Messungen (inklusive Volltext-Vergleich über alle drei Modellfamilien, Mehrfach-Wiederholungen zur Varianzmessung und einem interaktiven Web-Frontend) sind in Arbeit. Den gesamten Code, die Tagset-Zuordnung und die bisherigen eingefrorenen Vorhersagen finden Sie schon jetzt offen im Repository [DigitalHumanitiesCraft/mhd-pos-tagging-benchmark](https://github.com/DigitalHumanitiesCraft/mhd-pos-tagging-benchmark).

Sobald die neuen Läufe ausgewertet sind, erscheint der vollständige Beitrag wieder unter dieser Adresse.
