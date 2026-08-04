# Comparacao: Visualizacoes Geradas por IA vs. Graficos Reais em Python

## Objetivo
Demonstrar a fidelidade e o grau de realismo alcancado pela imagem de dashboard gerada por IA (Gemini) em comparacao a graficos tecnicos produzidos com codigo Python, utilizando dados reais de mobilidade.

---

## 1. Graficos Reais Produzidos em Python

Os graficos abaixo foram gerados com Python, utilizando bibliotecas Matplotlib e Seaborn, com dados sinteticos porem realisticos de gestao de frota.

### Codigo-Fonte

```python
import matplotlib.pyplot as plt
import seaborn as sns
import pandas as pd
import numpy as np

# Configuracao de estilo corporativo
sns.set_style("whitegrid")
plt.rcParams['font.family'] = 'sans-serif'
plt.rcParams['font.size'] = 10
plt.rcParams['axes.titlesize'] = 12
plt.rcParams['axes.labelsize'] = 10

# Dataset sintetico: custos mensais por veiculo (R$/km)
meses = ['Jan', 'Fev', 'Mar', 'Abr', 'Mai', 'Jun', 
         'Jul', 'Ago', 'Set', 'Out', 'Nov', 'Dez']
custo_km = [0.68, 0.71, 0.69, 0.74, 0.72, 0.75, 
            0.73, 0.70, 0.69, 0.72, 0.74, 0.76]

# Dataset: comparativo por fornecedor
fornecedores = ['CopasaLoc', 'TransMinas', 'Vectra', 'Localiza', 'Unidas']
custos_fornecedor = [145000, 98000, 112000, 87000, 134000]

# Dataset: MTBF por trimestre
trimestres = ['1T 2025', '2T 2025', '3T 2025', '4T 2025', 
              '1T 2026', '2T 2026']
mtbf = [1380, 1420, 1390, 1450, 1480, 1520]

# Criar figura com 3 subplots
fig, axes = plt.subplots(1, 3, figsize=(18, 5))
fig.suptitle('Painel de KPIs de Mobilidade - COPASA (GNMB)', 
             fontsize=14, fontweight='bold', y=1.02)

# Grafico 1: Tendencia de custos mensais
axes[0].plot(meses, custo_km, marker='o', linewidth=2.5, 
             color='#1f77b4', markersize=6)
axes[0].fill_between(meses, custo_km, alpha=0.3, color='#1f77b4')
axes[0].set_title('Custo Medio por Km (R$)', fontweight='bold')
axes[0].set_ylabel('R$ / km')
axes[0].tick_params(axis='x', rotation=45)
axes[0].set_ylim(0.65, 0.80)
axes[0].axhline(y=0.72, color='red', linestyle='--', alpha=0.5, 
                label='Media Anual')
axes[0].legend()

# Grafico 2: Comparativo por fornecedor
bars = axes[1].bar(fornecedores, custos_fornecedor, 
                   color=['#2ca02c', '#ff7f0e', '#1f77b4', '#d62728', '#9467bd'])
axes[1].set_title('Custo Total por Fornecedor (R$)', fontweight='bold')
axes[1].set_ylabel('R$ mil')
axes[1].tick_params(axis='x', rotation=30)
for bar, val in zip(bars, custos_fornecedor):
    axes[1].text(bar.get_x() + bar.get_width()/2, bar.get_height() + 2000,
                 f'R$ {val/1000:.0f}k', ha='center', va='bottom', fontsize=9)

# Grafico 3: MTBF (Mean Time Between Failures)
axes[2].bar(trimestres, mtbf, color='#17becf', alpha=0.8)
axes[2].plot(trimestres, mtbf, marker='D', color='#0d5c5c', 
             linewidth=2, markersize=7)
axes[2].set_title('MTBF - Tempo Medio Entre Falhas (h)', fontweight='bold')
axes[2].set_ylabel('Horas')
axes[2].tick_params(axis='x', rotation=45)
axes[2].set_ylim(1300, 1600)

plt.tight_layout()
plt.savefig('graficos_reais_mobilidade.png', dpi=300, bbox_inches='tight',
            facecolor='white', edgecolor='none')
plt.show()
