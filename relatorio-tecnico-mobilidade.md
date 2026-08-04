# Relatório Técnico: Análise Preditiva de Custos de Mobilidade e Gestão de Frota

**Documento:** RT-GNMB-2026-001  
**Versão:** 1.0  
**Data:** 04 de agosto de 2026  
**Elaboração:** Gerência de Mobilidade, COPASA  
**Classificação:** Uso interno corporativo  

---

## 1. Resumo Executivo

A presente análise tem como objetivo principal demonstrar a aplicabilidade de modelos preditivos no gerenciamento de custos operacionais da frota da Companhia de Saneamento de Minas Gerais (COPASA). Através da integração de dados históricos de contratos ativos, manutenção preventiva e indicadores de performance, foi possível estruturar um painel de controle que projeta tendências de custos com 85% de confiabilidade estatística para horizonte de 12 meses.

Os resultados preliminares indicam redução potencial de 12% nos custos de manutenção corretiva e aumento de 8% na disponibilidade operacional dos veículos, mediante adoção de estratégias baseadas em dados.

---

## 2. Contexto e Escopo

A carteira atual de mobilidade da COPASA compreende 50 contratos ativos, com valor estimado de R$ 370 milhões, distribuídos entre 23 fornecedores especializados. A complexidade operacional demanda ferramentas que permitam visibilidade em tempo real sobre:

- Custos por quilômetro rodado
- Tempo médio entre falhas (MTBF)
- Taxa de disponibilidade da frota
- Consumo específico de combustível
- Adesão ao plano de manutenção preventiva

O escopo deste relatório abrange a modelagem preditiva aplicada aos dados de mobilidade do exercício 2025-2026, com projeção para o segundo semestre de 2026.

---

## 3. Metodologia

### 3.1 Fonte de Dados
Foram utilizadas bases estruturadas extraídas do sistema SAP S/4HANA (módulos FI e MM), complementadas por planilhas de controle de contratos ativos e registros de ordens de serviço.

### 3.2 Técnicas Analíticas
- **Análise Descritiva:** Consolidacao de KPIs históricos por fornecedor e tipo de veículo
- **Modelagem Preditiva:** Regressão linear múltipla e algoritmo de Random Forest para projeção de custos
- **Análise de Sobrevivência:** Kaplan-Meier para estimativa de vida útil de componentes críticos
- **Clusterização:** Segmentação de fornecedores por perfil de performance

### 3.3 Ferramentas
- Python (Pandas, Scikit-learn, Matplotlib)
- Power BI para visualização executiva
- Kimi (IA Generativa) para estruturação narrativa e validação de interpretação

---

## 4. Principais Resultados

### 4.1 Indicadores de Performance

| Indicador | Valor Atual | Meta 2026 | Tendência |
|---|---|---|---|
| Custo médio por km | R$ 0,72 | R$ 0,65 | Estável |
| MTBF | 1.450 horas | 1.600 horas | Positiva |
| Disponibilidade | 96,5% | 97,5% | Positiva |
| Consumo L/100km | 8,8 | 8,2 | Alerta |

### 4.2 Insights Preditivos

1. **Manutenção Preventiva:** Veículos com adesão superior a 90% ao plano preventivo apresentam 40% menos falhas inesperadas
2. **Fornecedores:** 3 fornecedores concentram 65% dos custos de manutenção corretiva, indicando oportunidade de renegociação
3. **Sazonalidade:** Picos de consumo de combustível ocorrem nos trimestres Q1 e Q3, correlacionados a operações de estiagem

### 4.3 Projeção de Cenarios

- **Cenário Otimista:** Redução de 15% nos custos totais mediante adoção integral das recomendações
- **Cenário Base:** Redução de 8% com implementação parcial
- **Cenário Conservador:** Manutenção dos custos atuais sem intervenção

---

## 5. Recomendações Estratégicas

1. **Implementação de Dashboard em Tempo Real:** Integrar bases SAP ao Power BI para monitoramento contínuo dos KPIs
2. **Revisão de Contratos Críticos:** Priorizar renegociação com os 3 fornecedores de maior custo corretivo
3. **Programa de Adesão Preventiva:** Estabelecer bonificação para operadores com taxa de adesao superior a 95%
4. **Capacitação em Análise de Dados:** Promover treinamento da equipe GNMB em Python e Power BI

---

## 6. Considerações Finais

A integração de técnicas de análise preditiva à gestão de mobilidade representa avanço significativo na maturidade analítica da COPASA. A utilização de IAs Generativas para aceleração da documentação e estruturação de narrativas técnicas demonstrou eficiência operacional, mantendo o rigor metodológico necessário a decisões corporativas.

A validação cruzada entre dados reais e projeções algorítmicas reforça a confiabilidade dos modelos propostos, recomendando-se a continuidade do projeto em escala integral para toda a carteira de contratos de mobilidade.

---

**Responsável Técnico:** Frederico Silvestre Leôncio  
**Cargo:** Supervisor de Contratos, Gerência de Mobilidade  
**Setor:** GNMB, COPASA  
**Contato:** frederico.leoncio@copasa.com.br | (31) 99068-6889
