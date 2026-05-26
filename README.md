   - João Gabriel C. M. Santos – RM:563953
   - Miguel dos Santos de Andrade –RM:563516
   - Pedro Henrique da Silva –RM:566235



# Sistema de Gerenciamento de Missões Espaciais
Este projeto simula um sistema de gerenciamento de missões espaciais utilizando estruturas de dados clássicas em Python:
- Fila de prioridade (`heapq`)
- Pilha para registro de falhas
- Múltiplas empresas operando missões
- Simulação de sucesso e falha
---
## Objetivo
Simular a execução de 35 missões espaciais distribuídas entre 5 empresas fictícias, aplicando conceitos de:
- Estruturas de dados (fila e pilha)
- Prioridade de execução
- Controle de falhas
- Organização modular em funções
---
## Empresas envolvidas
- AeroNova Dynamics  
- Vértice Espacial Technologies  
- Skyforge Aerospace Group  
- Orion Space Labs  
- Helix Aerospace  
---
## Como funciona
### Fila de prioridade
As missões são organizadas usando `heapq`, onde:
- Menor valor = maior prioridade
- Cada empresa possui uma prioridade inicial
---
### Execução das missões
1. As missões são colocadas na fila de prioridade
2. O sistema executa as missões uma a uma
3. Cada missão pode:
   - Ter sucesso
   - Falhar (com 25% de chance)
---
### Registro de falhas (Pilha)
- Missões que falham são armazenadas em uma pilha (`stack`)
- Não há reprocessamento automático
- A pilha serve apenas como histórico de falhas
---
