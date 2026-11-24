---
name: usar-brave
description: Usar o Brave no Mac para abrir sites e tirar prints; Chrome não está instalado
metadata:
  type: feedback
---

Para abrir sites e tirar prints, usar o Brave, não Chrome/Firefox.

**Why:** o usuário pediu explicitamente; Chrome não está instalado, então `claude-in-chrome` não funciona.
**How to apply:** no Mac: `open -a "Brave Browser" <url>` para abrir; print headless com `"/Applications/Brave Browser.app/Contents/MacOS/Brave Browser" --headless --screenshot=<arquivo> --window-size=390,844 <url>`. Quando for preciso configurar algo num site, abrir a página e entregar os textos prontos para colar. Fluxo completo em {{REPO}}/FLOW.md.
