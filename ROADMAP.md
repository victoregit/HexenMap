# 🗺️ Roadmap de Desenvolvimento — Hexen Map

**Português (Brasil)** · [English](ROADMAP.en.md)

Este documento apresenta os próximos grandes marcos planejados para o **Hexen Map**, priorizando melhorias práticas de exploração solicitadas pela comunidade, automação não invasiva e estabilização de sistemas.

**Atualização de estado — 16/11/2026:** o usuário confirmou o funcionamento do exportador nas duas plataformas e o reconhecimento dos mapas, incluindo os subterrâneos, no escopo atual. Essas frentes passam para manutenção e proteção contra regressões; uma nova validação geral não é pré-requisito para os próximos recursos.

| Frente | Estado atual |
| --- | --- |
| Exportador AppSample / HoYoLAB | Implementado e validado pelo usuário no escopo atual |
| Reconhecimento de mapas e camadas subterrâneas | Validado pelo usuário no escopo atual |
| Temporizadores de recursos | Próximo marco proposto; qualificar as regras e integrar o motor existente |
| Rotas de farm guiadas | Marco seguinte proposto; começar por rotas curadas e avanço manual |

---

## 🎯 Estado das Frentes e Próximos Recursos

### 1. 🌿 Rotas de Farm Guiadas (Materiais, Baús e Artefatos)
- **Rotas Passo a Passo no Overlay:** Visualização sequencial e interativa de rotas otimizadas sobre o minimapa e o mapa expandido.
- **Rotas de Especialidades Regionais:** Rotas dedicadas aos materiais de ascensão de personagens (ex.: Flores da Seda, Besouros Onikabuto, Fungos Fluorescentes).
- **Rotas de Baús e Quebra-cabeças:** Trilhas por sub-regiões para guiar 100% da exploração de mapas novos e antigos.
- **Rotas de Artefatos Diários (1★ e 2★):** Sequência otimizada com contagem do limite diário de inspeções (100 spots/dia).
- **Avanço Inteligente de Rota:** O próximo ponto da rota se destaca automaticamente conforme o jogador coleta o item atual ou se aproxima dele.

---

### 2. ⏳ Temporizadores de Reset de Recursos (Respawn Timers)
- **Especialidades e Flores Locais (48 horas):** Contagem regressiva precisa em tempo real iniciada no momento exato da coleta (automática ou manual).
- **Minérios:**
  - Pedaço de Ferro: 24 horas.
  - Pedaço de Ferro Branco: 48 horas.
  - Pedaço de Cristal, Cristal Mágico e Ametista: 72 horas.
- **Inimigos de Elite e Monstros Comuns:** Reset alinhado ao horário oficial do servidor (04:00 da manhã do fuso horário da conta).
- **Chefes de Mundo:** Timer curto de respawn (3 minutos) após sair da arena.
- **Indicadores Visuais de Status:** Pins coletados permanecem em cinza com indicador de tempo restante e recuperam a cor brilhante quando o recurso estiver disponível novamente.

---

### 3. 🌐 Integração com o Mapa Oficial da HoYoverse (HoYoLAB)

**Status: exportador implementado e validado pelo usuário em 16/11/2026, nas duas plataformas atendidas.**

- **Entregue:** exportação dos coletados do AppSample e HoYoLAB, conversão dos IDs suportados e importação no aplicativo com prévia, confirmação e backup.
- **Manutenção:** preservar esse funcionamento ao atualizar sites, navegadores, catálogo e correspondências entre IDs. Os cenários validados devem alimentar os testes de regressão.
- **Evoluções futuras:** ampliação de cobertura e melhorias na experiência de importação. Sincronização contínua ou bidirecional seria uma funcionalidade nova e não faz parte desse aceite.

---

### 4. 🕳️ Correção e Calibração dos Mapas Subterrâneos (Cavernas Multicamadas)

**Status: reconhecimento de mapas, incluindo os subterrâneos e suas camadas no escopo atual, validado pelo usuário em 16/11/2026.**

- **Entregue e validado:** reconhecimento e alinhamento dos mapas subterrâneos atualmente atendidos.
- **Manutenção:** conservar os resultados aceitos ao modificar reconhecimento, captura ou referências visuais.
- **Expansões futuras:** novas áreas e referências adicionais serão tratadas como ampliações de cobertura, sem reabrir genericamente a etapa já validada.

---

## 🛠️ Fases de Implementação

```mermaid
flowchart TD
    A["Base validada pelo usuário<br>• Exportador nas duas plataformas<br>• Reconhecimento de mapas subterrâneos"] --> B["Próximo marco proposto: Temporizadores<br>• Conferir regras por recurso e servidor<br>• Integrar prazos e estados dos pins"]
    B --> C["Marco seguinte proposto: Rotas Guiadas<br>• Rotas curadas e avanço manual<br>• Evoluir com coletas confirmadas"]
    A -.-> D["Manutenção contínua<br>• Regressões e compatibilidade<br>• Novas áreas como expansão de cobertura"]
```

---

## 💬 Sugestões e Acompanhamento

Tem uma sugestão ou encontrou um caso específico para incluir nas correções?
- Use o botão **Report** no rodapé do painel do Hexen Map.
- Acompanhe e contribua nas [Discussões do GitHub](https://github.com/victoregit/HexenMap/issues).
