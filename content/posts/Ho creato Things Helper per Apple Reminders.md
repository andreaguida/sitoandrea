---
title: Ho creato Things Helper per Apple Reminders
date: 2026-12-14T10:59:00+02:00
draft: false
description: "Un piccolo progetto del weekend"
---

![Reminders Helper](/posts/remhelp.png)

**[Things](https://culturedcode.com/things/)** è una delle app più belle e curate al mondo. Usarla è sempre un piacere, e lo testimonia anche il [riconoscimento che gli ha conferito nel 2026 Apple](https://www.apple.com/newsroom/2026/12/apple-reveals-the-winners-of-the-2026-app-store-awards/). Si tratta, tuttavia, di un'app ferma da un bel po' di tempo: mancano allegati, condivisione online dei promemoria e reminder basati sulla posizione. 

Nel periodo in cui Cultured Code si sedeva un po' sugli allori, Apple ha migliorato di molto la sua app Promemoria, che in termini di design ha ancora molto da imparare da Things, ma come funzionalità è davvero top: supporta allegati, promemoria basati sulla posizione, condivisione online e perfino le tabelle Kanban.

Alla luce di quanto appena detto, ho iniziato a usare sempre più **Apple Reminders** al posto di Things e, devo dire, mi ci trovo bene. C'è però una cosa che mi è sempre mancata tremendamente: l'**helper di Things**, quello che permette di inserire rapidamente promemoria nell'app catturando automaticamente la pagina in primo piano di Safari, la mail selezionata ecc. 

Ecco quindi che con il mio amico _Claudio_ (Claude) ho dedicato un weekend a creare **[Reminders Helper](https://github.com/andreaguida/remindershelper)**: **un helper come quello di Things che però consente di inserire rapidamente promemoria in Apple Reminders**. 

È **gratis**, **open source** e permette anche di inserire promemoria in **linguaggio naturale**. Pesa meno di 20MB sulla RAM se si nasconde l'icona nella barra dei menu, altrimenti una sessantina. Supporta anche la lingua inglese e cattura non solo URL di Safari e link alle mail, ma anche link ai file aperti nelle applicazioni in primo piano.

Ovviamente ricordo che io non sono un developer, ho realizzato questa piccola app principalmente per me, quindi sicuramente ci sarà qualche bug qua e là, ma ho pensato potesse servire a qualcuno. Se la provate, fatemi sapere come vi sembra!