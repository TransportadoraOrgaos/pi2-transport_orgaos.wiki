# Objetivo
O documento de arquitetura aborda o comportamento da arquitetura e como as decisões e regras de negócio impactam na arquitetura do sistema. Esse documento tem como finalidade trazer uma visão geral da arquitetura usada no sistema.

# Representação Arquitetural
A arquitetura do sistema é dividida entre:

## Sistema Web
No sistema Web ficará disposta as informações do sensoriamento da transportadora e informações de localização pelo GPS integrado. Este sistema terá como servidor a Raspberry Pi e os usuários poderão se conectar e visualizar o transporte do órgão.

## Sistema Interno
Para o sistema implementado junto ao módulo eletrônico da transportadora será utilizado a linguagem de programação C++, que será responsável pela transmissão e recepção dos dados por meio dos sensores e circuitos. 
Este sistema será integrado junto ao sistema web por meio de arquitetura cliente-servidor.

# Metas e Restrições de Arquitetura

# Tecnologias Adotadas

# Visão de Implantação

 

 