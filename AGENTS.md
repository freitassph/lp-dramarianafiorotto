# AGENTS.md — LP Dra. Mariana Fiorotto

## Escopo

Landing page estática construída de `src/` para `public/`. Use `README.md` para escopo, `package.json` para comandos e `scripts/build.js` apenas ao tocar o pipeline; abra só as fontes alteradas. Não há AIOX neste repo.

Use `pedro-lp-masterpiece` como harness da página e carregue design, copy, compliance e LGPD apenas conforme a tarefa. Claims médicos, identidade, CRM/RQE, contatos, fotos e endereço exigem fonte e aprovação aplicável. Não misture dados de outros clientes nem prometer resultado.

## Execução

```bash
npm run build
npm run lint:html
```

`build:css` e `build:js` concatenam arquivos em ordem; preserve a ordem e valide o artefato gerado. `optimize:images` altera assets e deve ser usado somente quando imagens estiverem no escopo. `audit` requer servidor local e produz relatório; não o trate como obrigatório para mudança textual pequena.

UI alterada exige browser QA desktop/mobile, foco, CTA/formulário, console, links e overflow. Envio real, commit, push, deploy, domínio ou tracking só quando pedidos; não reconfirme.
