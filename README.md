# Tech@Home Covers View

![Tech@Home](assets/logo.png)

**Release candidate / Candidato a release:** `1.0.0-rc.2` — requires integrator validation.

Vista Quiet Luxury para todos os estores elegíveis, descobertos pela label nativa `Cover` e agrupados por piso e divisão. Preserva `custom:techathome-covers-view`.

## Funcionalidades / Features

- Estados `open`, `closed`, `opening`, `closing`, posição válida 0–100% e indisponibilidade.
- Supported features para Open, Close e Stop.
- Controlos individual, divisão, piso e global com alvos deduplicados.
- Stop permanece disponível durante um Open/Close pendente e durante refresh; um Stop compensatório é reenviado depois do pedido anterior terminar para reduzir o risco de processamento tardio.

## Instalação / Installation

Adicionar `https://github.com/techathome21/techathome-covers-view` ao HACS como repositório personalizado **Dashboard**, instalar a release candidate e recarregar o frontend. Manualmente, copiar o JS para `/config/www/` e criar um recurso `module` em `/local/techathome-covers-view.js`.

```yaml
type: custom:techathome-covers-view
grid_options:
  columns: full
```

O integrador cria manualmente a vista e Navigation Path. Etiquetar apenas entidades finais. Grupos HA etiquetados podem comandar membros fora do âmbito e devem ser evitados quando se sobrepõem.

## Upgrade, rollback e troubleshooting

Guardar YAML e versão anterior. Validar Open→Stop e Close→Stop em equipamentos controlados antes de clientes. Para rollback, selecionar uma release anterior no HACS ou restaurar o JS e limpar cache. Falhas de serviço são apresentadas no cartão.

## Validação e limitações / Validation and limitations

LAB 0.1.1 foi aceite em 2026-12-15, incluindo conta não administradora, mas bloqueava Stop durante pedidos pendentes. A correção RC é funcionalmente diferente e ainda não tem validação física. Testes automatizados usam mocks; não acionam equipamentos. HACS real e matriz de dispositivos estão pendentes.

Related: [Home Card](https://github.com/techathome21/techathome-home-card), [classic Room Card](https://github.com/techathome21/techathome-room-card), Adaptive Room View and Lighting View.

## Licença / License

MIT — ver [LICENSE](LICENSE). SPDX-License-Identifier: `MIT`.

Physical validation: [STOP01–STOP11 LAB checklist](docs/COVERS_STOP_LAB_CHECKLIST.md).
