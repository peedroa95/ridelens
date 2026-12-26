# RideLens

Copiloto inteligente para motoristas e motoboys na **Uber**, **99** e **inDrive** — com **OCR, cálculos e histórico 100% locais no celular**, sem anúncios e sem toques automáticos na tela.

🌐 **Site oficial e download:** https://peedroa95.github.io/ridelens/  
⬇️ **Download direto (última versão):** [RideLens.apk](https://github.com/peedroa95/ridelens/releases/latest/download/RideLens.apk)  
📦 **Releases e Checksums:** [GitHub Releases](https://github.com/peedroa95/ridelens/releases/latest)

---

## Principais recursos

- **Semáforo em tempo real (Verde / Amarelo / Vermelho):** exibe **R$/km**, **R$/hora** e **lucro líquido (%)** descontando seu custo por km e respeitando sua tarifa mínima.
- **Leitura híbrida (Uber + 99 + inDrive):** lê ofertas nativas da Uber (incluindo segundo plano e Radar) e faz reconhecimento local com **Google ML Kit OCR** para os cards da 99.
- **Nota do passageiro colorida:** Verde (`4,90+`), Amarelo (`4,80–4,89`) e Vermelho (`< 4,80`), com **toque no balão para fechar na hora**.
- **Alertas rápidos de risco:** avisa passageiro novo (poucas corridas) e embarque muito longe.
- **Print automático (após 2s) com filtro por cor:** salva em `Pictures/RideLens` na Galeria apenas nas cores que você escolher.
- **Meta do dia & financeiro:** controle de ganhos concluídos, taxa/passe diário, abastecimentos e quanto falta para bater a meta líquida do dia.
- **Aviso automático de atualização no app:** verifica silenciosamente no GitHub Releases se existe versão nova e exibe um banner com o botão **Atualizar**.

---

## Privacidade

- Todo o OCR, os cálculos de corrida, os prints e o histórico financeiro ficam **100% no seu aparelho**.
- A permissão de internet é utilizada exclusivamente para consultar a API pública do GitHub Releases e avisar quando há uma atualização disponível.
- O RideLens **nunca** realiza toques, aceites ou recusas automáticas.

---

## Como instalar (Android 11+)

1. Baixe o **[RideLens.apk](https://github.com/peedroa95/ridelens/releases/latest/download/RideLens.apk)** e toque nele para instalar *(libere "Instalar apps desconhecidos" se o Android pedir)*.
2. **No Android 13, 14 ou 15** *(apenas na 1ª instalação fora da Play Store)*:
   - Abra **Configurações → Aplicativos → RideLens**.
   - Toque nos **3 pontinhos (`⋮`)** no canto superior direito → **"Permitir configurações restritas"**.
3. Abra o **RideLens**, toque em **Acessibilidade → Apps instalados → RideLens** e ative o serviço.
4. *(Recomendado)* Em **Bateria**, marque **Sem restrições** para manter o app ativo em segundo plano.
5. Preencha seu **Custo/km** e suas **Metas** e toque em **SALVAR CONFIGURAÇÕES**.
