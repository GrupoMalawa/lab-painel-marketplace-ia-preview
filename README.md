# Preview — Painel Marketplace IA

Preview estático do Painel Marketplace IA para validação visual.

- Sem tokens reais.
- Sem ações de escrita no Mercado Livre.
- Dados: snapshot seguro do piloto NOVI_ + resumo seguro do lote real ML 03.
- Build configurado com basePath do GitHub Pages.
- Inclui ML 01 diagnóstico, ML 02 por SKU, ML 03 conteúdo/cauda longa, ML 03 real com ranking de oportunidades, fila simulada de aprovação ML 03 real, detalhe /aprovacoes-ml03/[id], base Prisma de ApprovalRequest/AuditLog no app interno e botões internos de decisão.
- Na preview pública os botões permanecem visuais porque GitHub Pages não roda API; no app interno aprovar/rejeitar grava no banco sem Mercado Livre.
