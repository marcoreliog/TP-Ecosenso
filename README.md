# 🌊 EcoSenso - Monitoramento de Macrodrenagem Urbana

> **Trabalho Prático 2: Projeto de Design** > **Disciplina:** DCC220 - Introdução à Interação Humano-Computador  
> **Universidade Federal de Minas Gerais (UFMG)**

![Status](https://img.shields.io/badge/Status-Finalizado-success)
![ODS](https://img.shields.io/badge/ODS-11%20Cidades%20Sustent%C3%A1veis-blue)
![Tech](https://img.shields.io/badge/Tech-HTML%20%7C%20CSS%20%7C%20JS-yellow)

## 📄 Sobre o Projeto

O **EcoSenso** é um protótipo de alta fidelidade de um sistema de suporte à decisão para monitoramento de enchentes e gestão de redes de sensores IoT (LoRaWAN). O projeto foi desenvolvido alinhado ao **ODS 11 da ONU** (Cidades e Comunidades Sustentáveis), focando na redução de desastres naturais.

O sistema simula uma estação de controle (GCS - Ground Control Station) utilizada por engenheiros e defesa civil, permitindo monitoramento em tempo real, diagnóstico de hardware e validação humana de alertas críticos.

## 🚀 Funcionalidades Principais

### 1. Monitoramento & Telemetria
- **Mapa Tático em Grid:** Visualização geoespacial de sensores espalhados por pontos críticos de Belo Horizonte (Pampulha, Vilarinho, Arrudas, etc.).
- **Simulação em Tempo Real:** Dados de nível de água e bateria gerados dinamicamente via JavaScript.
- **Gráficos Interativos:** Utilização da biblioteca `Chart.js` para plotar histórico de nível da água.

### 2. Cenários de Crise (Design de Interação)
- **Detecção de Anomalias:** O sistema simula automaticamente uma enchente no sensor **S-204 (Córrego do Onça)** após 8 segundos de uso.
- **Validação Humana:** Modal de decisão que exige confirmação do operador antes de acionar sirenes (Human-in-the-loop).

### 3. Acessibilidade & Inclusão (IHC)
- **Temas Dinâmicos:** Alternância entre **Modo Escuro (Cyberpunk/Tático)** e **Modo Claro (Alto Contraste)** para visibilidade sob luz solar.
- **Escalabilidade:** Controle de Zoom (A+/A-) integrado na interface para operadores com baixa visão.

### 4. Ferramentas de Engenharia (Simulação Avançada)
- **Terminal Root:** Um shell interativo simulado (acessível via rodapé) aceitando comandos como `status`, `list`, `reboot`.
- **Simulação de Falha de Rede:** Botão "Kill Switch" que simula a perda de conexão com o Gateway, alterando o estado da interface (Heurística: Visibilidade do Status).
- **Radar Meteorológico:** Camada visual
