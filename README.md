# 📄 ChargeGrid Hub 2.0 - Documentação Técnica (DSA)

**Projeto:** Challenge GoodWe  
**Sprint:** 2  
**Disciplina:** DSA (Estrutura de Dados e Algoritmos)  
**Grupo:**

| RM     | Nome                         |
| ------ | ---------------------------- |
| 573572 | Arthur Primo Brandão         |
| 568956 | Felipe Gouveia Braga         |
| 568990 | Isaías Hörlle Sobral         |
| 570556 | Leandro Cavaccini Brito      |
| 568692 | Lucas Dorice Dos Santos      |
| 571699 | Vinicius de Oliveira Coppola |

---

## 1. Visão Geral do Sistema

O **ChargeGrid Hub 2.0** é uma interface web interativa e um simulador de gestão de recarga elétrica inteligente. O sistema emula o funcionamento de um eletroposto moderno operando no limite de sua capacidade elétrica (gargalo de rede), sendo responsável por decidir matematicamente **quando**, **como** e **para quem** a energia será entregue.

O projeto atende a todos os critérios da avaliação de Estruturas de Dados, demonstrando aplicações de ordenação avançada (Sorting), simulação temporal (Event Loops), cálculo de taxas dinâmicas e telemetria (OCPP/MODBUS).

> [!TIP]
> O painel é totalmente construído utilizando HTML5, CSS3 avançado e Vanilla JavaScript, mantendo alta performance e dispensando o uso de bibliotecas pesadas de reatividade.

---

## 2. Estrutura de Dados e Lógica Core

### 2.1. O Algoritmo de Redistribuição em Cascata (Waterfall Priority)

A funcionalidade mais crítica do sistema é impedir que a soma da potência puxada pelos veículos exceda o limite global imposto pelo disjuntor da estação. Caso a demanda supere o limite físico, o sistema não desliga — ele aplica uma **distribuição de energia baseada em regras estritas**.

Utilizando a função de ordenação `Array.prototype.sort()` do JavaScript, a fila de veículos é continuamente reorganizada com base em 4 critérios de desempate:

1. **Tipo de Usuário (Contrato):** VIP > Frota > Comum.
2. **Ordem de Chegada:** Veículos conectados primeiro têm precedência.
3. **Nível de Bateria (SOC):** Veículos mais descarregados têm preferência para "recarga emergencial".
4. **Potência de Conector:** Veículos de baixa potência capturam as "frestas" da rede primeiro, liberando a fila rapidamente.

#### 🧑‍💻 Trecho de Código Explicativo:

```javascript
// Ordenar elegíveis conforme as 4 regras de prioridade do escopo
elegiveis.sort((a, b) => {
  // 1. Tipo de usuário (pesos definidos estaticamente)
  if (PESO_PRIORIDADE[b.tipoUsuario] !== PESO_PRIORIDADE[a.tipoUsuario]) {
    return PESO_PRIORIDADE[b.tipoUsuario] - PESO_PRIORIDADE[a.tipoUsuario];
  }
  // 2. Ordem de chegada (ID sequencial: id menor chegou antes)
  if (a.id !== b.id) {
    return a.id - b.id;
  }
  // 3. Menos bateria cheia ganha prioridade (Soc menor)
  if (a.socAtual !== b.socAtual) {
    return a.socAtual - b.socAtual;
  }
  // 4. Menor potência de conector preenche as frestas (Desempate final)
  return a.maxPotencia - b.maxPotencia;
});
```

---

### 2.2. Tarifação Dinâmica de Energia

A tarifa-base calculada durante os estudos da disciplina de MMC é influenciada dinamicamente pelo cenário da rede no exato momento da recarga, aplicando um modelo de precificação inteligente.

- **Horário de Pico:** Entre as 18h e 21h, aplica-se uma taxa extra de 25% na tarifa devido à demanda nacional de eletricidade.
- **Sobrecarga de Rede Local:** Se mais de 75% da capacidade física da estação estiver sendo exigida pelos veículos conectados simultaneamente, adiciona-se 15% ao valor da tarifa.

#### 🧑‍💻 Trecho de Código Explicativo:

```javascript
function calcularTarifaAtual() {
  let tarifa = tarifaBaseUnica; // Valor base (ex: 4.26)
  let hora = tempoSimulado.getHours();

  // Regra 1: Horário de Pico (18h - 21h)
  let isPico = hora >= 18 && hora < 21;
  if (isPico) tarifa *= 1.25;

  // Regra 2: Alta Demanda do Sistema local
  let usoRelativo =
    limitePotenciaGlobal > 0 ? potenciaAtualUsada / limitePotenciaGlobal : 0;
  if (usoRelativo > 0.75) tarifa *= 1.15; // +15% de custo

  tarifaAtual = tarifa;
  return tarifa;
}
```

---

### 2.3. Simulador Físico: Curva de Carga Li-Ion (BMS)

Baterias de Íons de Lítio sofrem com problemas térmicos se exigidas ao máximo quando estão perto da carga completa. O simulador implementa essa realidade física, manipulando a "Demanda do Veículo" conforme seu SOC aumenta, garantindo longevidade da bateria virtual.

```javascript
// Aplicar Curva de Carga de Bateria Li-Ion realista
elegiveis.forEach((s) => {
  let fatorCarga = 1.0; // 100% de puxada de potência
  if (s.socAtual >= 80 && s.socAtual < 90)
    fatorCarga = 0.5; // Reduz a potência à metade na fase final (80%+)
  else if (s.socAtual >= 90) fatorCarga = 0.2; // Gotejamento térmico lento (90%+)

  s.demandaAtual = s.maxPotencia * fatorCarga;
});
```

_Isto explica o porquê de um veículo como o Volvo com limitador de 11kW repentinamente começar a puxar apenas 5.5kW no painel da aplicação!_

---

## 3. Interface Visual e UX (User Experience)

O painel central opera baseado em um Event Loop JavaScript (a função `simularTick`), que avança o tempo de forma assíncrona, redesenhando a UI por completo.

Para evitar comportamentos indesejados no re-render de cada segundo (como reiniciar uma animação CSS toda vez que a tela atualiza), aplicamos **Flags Condicionais** de estado (como `isNew`), manipulando o Virtual DOM apenas quando necessário.

```javascript
// Adiciona a animação "slideInUp" apenas na primeira renderização do novo Card
if (s.isNew) {
  card.style.animation = "slideInUp 0.5s ease-out forwards";
  s.isNew = false;
}
```

---

## 4. Integração e Logging: Telemetria Simulada

O painel lateral (console simulado) injeta em tempo real os relatórios estruturados nos formatos **OCPP** (JSON formatado de início/término e métricas) e **MODBUS RTU** (conversão de variáveis flutuantes em representação Hexadecimal exigida em registradores).

Os registros mais recentes aparecem fluídamente no topo, utilizando o método `container.insertBefore()` ao invés de inserções simplistas de array.

---

## 5. Galeria de Exemplos (Screenshots)

### 📸 Dashboard Principal e Histórico de Sessões

![Tela Inicial](prints/1.png)
_Legenda: Visão geral da rede. Veículos recebendo redistribuição justa e relatórios instantâneos de Custo Acumulado._

![Veículos Carregando](prints/2.png)
_Legenda: Veículos em carregamento e os dados sendo atualizados em tempo real._

![Carregamento Concluído](prints/3.png)
_Legenda: Veículos concluídos, gerando relatório e liberando rede para os próximos._

### 📸 Lógica de Modal e Verificação de Telemetria

![Modal de Conectar Novo Veículo](prints/4.png)
_Legenda: Colocando as informações do novo veículo para conectar na rede._

![Modal de Configurações Globais](prints/5.png)
_Legenda: Alterando as configurações globais da rede._

![Modal de Detalhes do Veículo](prints/6.png)
_Legenda: Detalhes específicos de carregamento (Demanda de Bateria vs Potência Alocada) calculados internamente._

### 📸 Relatório Final (Chart.js)

![Relatório de Faturamento](prints/7.png)
_Legenda: Gráfico dinâmico separando faturamento por categoria de perfil do cliente._

---
