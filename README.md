#  Musical Tesla Coil Interrupter — Arduino Mega 2560

Projeto de um gerador de pulsos (*Interrupter*) para **Bobina de Tesla de Estado Sólido (SSTC)** utilizando **Arduino Mega 2560**. O sistema processa sinais de áudio/MIDI recebidos do PC e modula a frequência de disparo dos arcos elétricos para reproduzir notas musicais.

---

## Arquitetura do Sistema

```text
[ PC / Spotify ] ──(Áudio / MIDI via USB/Serial)──> [ Arduino Mega 2560 ]
                                                           │
                                             (Sinal Pulsado PWM / Frequência)
                                                           │
                                                           ▼
                                               [ Isolador Óptico ]
                                                           │
                                                           ▼
                                               [ Driver / Transistores ]
                                                           │
                                                           ▼
                                                 [ Bobina de Tesla ]
