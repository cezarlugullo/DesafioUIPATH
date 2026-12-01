# DesafioUIPATH

Desafio de RPA em UiPath: cadastrar oportunidades de vendas a partir de um relatório web, usando uma fila do UiPath Orchestrator para ligar a extração ao cadastro.

## O que a automação faz

**Etapa 1: extração para a fila** (`ImportarParaFila.xaml`)
- Lê a tabela do relatório [Report: Opportunities](https://www.rpasamples.com/opportunities).
- Envia os itens em lote para a fila `Opportunities` do Orchestrator.

**Etapa 2: cadastro** (`PreencherForms.xaml`)
- Consome os itens da fila `Opportunities`.
- Cadastra no formulário do desafio só as oportunidades com origem **USA** ou **Germany**.
- Envia um e-mail ao final informando a conclusão.

O `Main.xaml` chama as duas etapas em sequência.

```
Report: Opportunities ──► ImportarParaFila ──► fila "Opportunities" (Orchestrator)
                                                     │
                                                     ▼
                         e-mail de conclusão ◄── PreencherForms (filtro USA/Germany)
```

O formulário usado no desafio (Google Forms) não está mais no ar. As capturas em [`Screenshots/`](DesafioRedesignUIPATH/Screenshots) mostram o fluxo rodando.

## Estrutura

```
DesafioRedesignUIPATH/
├── Main.xaml                       # chama as duas etapas
├── project.json                    # projeto UiPath (Studio 24.10, VB, Windows)
├── Project/
│   ├── AutomacaoImportarFila/
│   │   └── ImportarParaFila.xaml   # etapa 1: relatório → fila
│   └── AutomacaoExportarEPreencherForms/
│       └── PreencherForms.xaml     # etapa 2: fila → formulário → e-mail
└── Screenshots/
    ├── ExtrairReports.jpg
    ├── Main.jpg
    └── PreencherForms.jpg
```

## Como executar

1. Abra `DesafioRedesignUIPATH/project.json` no UiPath Studio (24.10 ou mais recente).
2. Conecte o Studio a um Orchestrator e crie uma fila chamada `Opportunities`.
3. Configure a conta de e-mail usada no envio final.
4. Rode o `Main.xaml`.

## Tecnologias

UiPath Studio, UiPath Robot e UiPath Orchestrator (filas).
