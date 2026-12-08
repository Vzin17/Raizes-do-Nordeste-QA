\# Análise do estudo de caso



\## 1. Contextualização da empresa



A empresa Raízes do Nordeste iniciou suas atividades como um pequeno estabelecimento, expandindo suas operações e conquistando novos clientes ao longo do tempo. Com esse crescimento, surgiram desafios tecnológicos relacionados à capacidade de atender às demandas das diferentes unidades da rede.



Trata-se de um modelo de negócio baseado na comercialização de alimentos da culinária nordestina por meio de uma rede de franquias que opera com múltiplos canais de atendimento. Essa estrutura busca conciliar a identidade regional dos produtos com processos escaláveis e canais de venda diversificados, respondendo a um cenário de expansão da rede e aumento da demanda.



O atendimento da rede de lanchonetes opera por meio de múltiplos canais, abrangendo o aplicativo mobile oficial, os totens de autoatendimento, o atendimento presencial no balcão e os pedidos para retirada rápida (pick-up).



Para sustentar o fluxo dessas operações, o sistema deve integrar recursos de gestão interna, controle de estoque e serviços externos de pagamento.



Diante desse cenário, torna-se necessário avaliar a qualidade, a segurança e a confiabilidade dos sistemas utilizados pela empresa, buscando contribuir para a continuidade de suas operações, a qualidade do atendimento ao cliente e a sustentabilidade de seu crescimento.









\## 2. Problemas identificados e riscos potenciais

Segurança da Informção: Exposição de dados sensíveis e falhas de transporte/configuração: Conexões sem criptografia forte (TLS antigo/mal configurado), portas/serviços expostos desnecessariamente ou configurações padrão inseguras nos sistemas e totens, colocando dados de clientes e transações em risco.



Privacidade e LGPD: Coleta excessiva de dados sem base legal: Aplicativos e totens exigindo CPF, e-mail, endereço completo e telefone mesmo para compras rápidas no balcão ou totem, sem necessidade real ou justificativa clara.


Desempenho e disponibilidade: Gargalos e degradação em horários de pico: Lentidão severa, timeouts e quedas de resposta durante picos de pedidos, prejudicando o tempo de atendimento nos totens, balcão e app. 



Integração entre Sistemas: Dessincronização de estoque e cardápio: Um item esgota na loja física (registrado no sistema de gestão), mas continua disponível no aplicativo de delivery ou no totem. O cliente compra, paga e só descobre depois que o produto não existe, gerando cancelamentos



Usabilidade e experiência do cliente: Inconsistência visual e funcional entre canais: A experiência de compra no aplicativo é totalmente diferente da interface do totem de autoatendimento, exigindo que o cliente "aprenda" a usar o sistema novamente dependendo de onde está comprando



Contorle de acesso, mudei a situação agora tá assim: Gargalos e degradação em horários de pico: Lentidão severa, timeouts e quedas de resposta durante picos de pedidos, prejudicando o tempo de atendimento nos totens, balcão e app.  



Falta de resiliência e tratamento de timeouts/retries na comunicação com o gateway: Quando o serviço externo de pagamentos demora a responder ou oscila em horários de pico, os sistemas atuais não gerenciam adequadamente retentativas, filas ou respostas pendentes — causando pagamentos duplicados, pedidos travados sem confirmação ou cobrança aprovada sem pedido registrado na cozinha/atendimento.  





Ausência de trilhas de auditoria completas e correlação de eventos entre sistemas: Os sistemas atuais não registram de forma consistente quem acessou ou alterou dados sensíveis, cancelou pedidos ou disparou ações críticas — além de faltarem identificadores únicos (correlation IDs) ou logs centralizados que liguem um pedido do app/totem até o pagamento e a gestão.

















\## 3. Objetivo geral



\## 4. Objetivos específicos



\## 5. Escopo do projeto



\## 6. Usuários do sistema

