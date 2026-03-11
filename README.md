```mermaid
   gantt
   %%%Definir titulo principal
   title Desenvolvimento de Software

   %%%Definir o formato data (Ano-Mês-Ano)
   dateFormat YYYY-MM-DD

   %%%Criação do agrupamento visual para as tarefas iniciais
   section Planejamento
   %%%'done': Tarefa concluida(fica cinza). 'req' é o ID da
   %%%tarefa - 2026-03-11 'data de inicio' 10 d - 'duracao'
   Requisitos :done, req, 2026-03-11, 10d

   %%%'active' Tarefa em andamento
   Design :active,des, 2026-03-20, 15d

   %%Criação do segunto bloco
   section Desenvolvimento

   %%%'crit' Define como tarefa critica
   Codificação 😵‍💫 :crit, dev, 2026-03-25, 30d

   %%%'after dev': Realiza a tarefa quando a tarefa dev terminar
   Teste :test, after dev, 15d

   section Lançamento
   Implantação : dep, after teste, 5d
   Treinamento: tra, after dep, 10d

```
