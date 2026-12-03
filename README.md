# mini-soc-wazuh

Objetivo: o que o laboratório simula e o que você queria aprender.
Arquitetura: um diagrama simples com servidor Wazuh, agentes e máquinas monitoradas.
Ambiente: versões e como foi montado, o suficiente para alguém reproduzir.
Casos de uso: 2 ou 3 cenários, como uma tentativa de login falha ou uma alteração em arquivo, cada um com o alerta gerado, um print e sua análise do que significa.
Regras ou ajustes seus: regras customizadas, decoders ou filtros que você criou.
Próximos passos: é aqui que entra a ideia de adicionar IA ao monitoramento.


# 🛡️ Mini SOC com Wazuh

Laboratório pessoal para praticar monitoramento e análise de alertas de segurança com o Wazuh.

![Status](https://img.shields.io/badge/status-em_constru%C3%A7%C3%A3o-orange?style=flat-square)

## 🎯 Objetivo

Montar um ambiente de monitoramento do zero, gerar eventos reais e documentar como cada alerta é investigado, como um analista de SOC faria no dia a dia.

## 🖥️ Ambiente

| Componente | Detalhes |
|---|---|
| Servidor Wazuh | *(versão e sistema operacional)* |
| Agentes | *(quantidade e sistemas monitorados)* |
| Virtualização | *(VirtualBox, VMware, nuvem...)* |

## 🗺️ Arquitetura

*(adicionar diagrama simples em `docs/arquitetura.png`: servidor, agentes e fluxo dos eventos)*

## 🔍 Casos de uso

Cada análise segue o mesmo formato. Copie o modelo abaixo para cada caso novo.

### Caso 01 — *(nome do cenário)*

- **Cenário:** o que foi simulado ou observado
- **Alerta gerado:** regra, nível e descrição
- **Evidência:** `screenshots/caso-01.png`
- **Análise:** o que o alerta significa e se é falso positivo
- **Resposta:** o que eu faria como analista

## 📚 Aprendizados

*(preencher conforme o laboratório avança)*

## 🚧 Próximos passos

- [ ] Documentar a instalação e a conexão dos agentes
- [ ] Registrar os primeiros casos de uso
- [ ] Criar regras ou ajustes próprios
- [ ] Explorar o uso de IA para apoiar o monitoramento

## 📁 Estrutura do repositório

```
mini-soc-wazuh/
├── README.md
├── docs/           # instalação, arquitetura e anotações
└── screenshots/    # evidências dos alertas
```

⬅️ [Voltar aos projetos](https://github.com/Vlissxn/Projetos)
