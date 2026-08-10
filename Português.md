# 📺 CreaTV

**CreaTV** é um cliente não oficial de plataformas de *streaming* projetado especificamente para dispositivos **Android 4.1 a Android 10**. Ele permite acesso leve e otimizado a transmissões ao vivo.

---

## 🚀 Funcionalidades e Compatibilidade

O CreaTV oferece suporte às plataformas de streaming mais populares:

- 🟣 **Twitch**
- 🟢 **Kick**
- 🖤 **TikTok Live**
- 🔴 **YouTube Live** *(Implementado via iframe API para contornar restrições anti-bot)*

---

## ⚙️ Requisitos do Sistema

- **Sistema Operacional:** Android 4.1 (Jelly Bean) até Android 10 (Quince Tart).
- **Reprodutor de Vídeo Externo:** É **indispensável** ter um reprodutor de vídeo instalado no dispositivo para a exibição das transmissões.

---

## 🧪 Testes e Reprodutores Recomendados

- ❌ **Google Fotos:** É provável que falhe ou apresente problemas de incompatibilidade em versões antigas do Android.
- ✅ **VLC Player (Recomendado):** Recomenda-se fortemente o uso do **VLC Player**, pois oferece maior estabilidade, compatibilidade com transmissões de rede e recursos avançados como Picture-in-Picture (PiP).

---

## 💬 Suporte ao Chat

Atualmente, o chat ao vivo é **suportado apenas para a Twitch**.

### Como usar o chat?
1. Marque a caixa de seleção do chat dentro do aplicativo **CreaTV**.
2. Ao iniciar a transmissão, abra o reprodutor de vídeo (ex.: VLC Player) e pressione a opção **Minimizar / Picture-in-Picture (PiP)**.
3. O reprodutor ficará em uma pequena janela flutuante enquanto o chat é exibido e utilizado no fundo.

---

## ⚠️ Problemas Conhecidos e Notas Técnicas

### 1. Atrasos ou Reinício do Backend (Render.com)
Às vezes, ao reproduzir um vídeo do YouTube ou ao iniciar uma transmissão de outra plataforma, o aplicativo pode exibir **erros sem contexto** ou **timeout**.
- **Causa:** Para disponibilizar o aplicativo de forma totalmente gratuita, o servidor backend está hospedado na plataforma **Render.com** (plano gratuito). Se a instância entrar em modo de suspensão por inatividade, levará alguns segundos para reiniciar.
- **Solução:** Se a transmissão falhar na primeira tentativa, **basta aguardar 3 segundos e tentar novamente**.

### 2. Desempenho em Versões Antigas do Android (Android 4.1 - 4.4)
- Em dispositivos com Android 4.1 a 4.4 (Jelly Bean / KitKat), podem ocorrer **lags ou bugs** em transmissões do YouTube Live. Isso ocorre porque a `iframe API` do YouTube não é otimizada para a versão antiga do WebView do sistema.

---

## 🎨 Créditos

- **Design do logotipo:** zManuReal_

---

## 📄 Isenção de Responsabilidade

* **Aviso Legal:** O CreaTV é um cliente não oficial e não possui qualquer vínculo, patrocínio, aprovação ou associação oficial com Twitch, Kick, TikTok, YouTube ou Google.