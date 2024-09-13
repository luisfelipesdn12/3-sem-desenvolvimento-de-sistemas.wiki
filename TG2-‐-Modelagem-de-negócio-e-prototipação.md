# Modelagem de negócio e prototipação

## Modelo de Domínio

![image](https://github.com/user-attachments/assets/a0422b48-46f5-4f57-82c4-915a3855877f)

A modelagem foi realizada através da modificação de um modelo existente de E-commerce para carrinho de compras. A maior parte foi definida utilizando o modelo original, porém foi necessário adicionar novos tipos de usuário: um para cliente e outro para administrador, visto que no diagrama de casos de uso existiam dois atores. Outras classes adicionadas também foram baseadas em casos de uso, como a classe 'Relatório', baseada no caso de uso 'Gerar relatórios de vendas'. A classe 'Produto' do modelo original foi alterada para 'Alimento', uma vez que o sistema é voltado para vendas exclusivamente de produtos alimentícios. Algumas associações também foram criadas, como a de cadastro entre administrador e alimento, baseada nos casos de uso 'Cadastrar produtos' e 'Configurar sistema (preços, formas de pagamento)'. A associação de gerenciamento entre administrador e pedido foi baseada nos casos de uso 'Visualizar pedidos' e 'Alterar status do pedido', assim como a associação de geração entre administrador e relatório, baseada no caso de uso 'Gerar relatórios de vendas'.

## Prototipação

### Link de acesso ao figma
[Figma](https://www.figma.com/proto/4gYSxrNGKGTtZExPWBH77u/FIGMA-DESENVOLVIMENTO-DE-SISTEMAS?node-id=3-1345&node-type=canvas&t=dLj3DHTin7v79INM-1&scaling=scale-down&content-scaling=fixed&page-id=0%3A1)

## Imagens das telas -- Cliente

### Tela de Inscrição:
Onde ocorre o primeiro acesso do cliente, com os principais elementos como os campos de entrada dos dados pessoais do cliente

![image](https://github.com/user-attachments/assets/de5a6ab4-5863-45ca-91f5-314bc6029167)

### Tela de Login:
Onde o usuário loga em sua conta já criada anteriormente, tendo como principais elementos os campos de entrada e autenticação da senha

![image](https://github.com/user-attachments/assets/db4fd7ed-70f0-45cc-a42a-0c5b2ca47b9a)

### Tela do Perfil
Local onde o usuário acessa os dados pessoais inseridos anteriormente em sua inscrição

![image](https://github.com/user-attachments/assets/e2c4df5c-b950-4baf-85bb-cb43e959e043)

### Tela Menu
Permite a visualização do cardápio, tendo como principal elemento a visualização e separação dos tipos de comida e suas variadas opções

![image](https://github.com/user-attachments/assets/57da53af-039c-40f1-94bf-1b979c0bd64b)
![image](https://github.com/user-attachments/assets/5efdd991-664f-49cb-a742-2bc736eee0f4)
![image](https://github.com/user-attachments/assets/356e8019-380c-413f-82a4-6e8739deb316)

### Tela Pedido
Local onde é possível visualizar a comida selecionada e quantidade, atribuindo inserir ou excluir a quantidade desejada

![image](https://github.com/user-attachments/assets/cadc962c-de30-4974-bb94-3607d42e995e)

Para garantir que o pedido final tenha a comida e quantidade desejada pelo cliente, a tela abaixo permite a visualização final antes do pagamento

![image](https://github.com/user-attachments/assets/289cfa94-5b69-4e90-9e98-2a8a905f41fb)

### Tela Meios de Pagamento
Permite a escolha do meio de pagamento, com o valor total e bandeiras de cartão em destaque

![image](https://github.com/user-attachments/assets/61516ce9-de2f-444e-bafa-ececcd1e56ba)

### Tela Confirmação do Pagamento

![image](https://github.com/user-attachments/assets/854cf989-bce3-4ce3-8c5f-509f36405a40)

Confirmação do pagamento via PIX

![image](https://github.com/user-attachments/assets/e874e969-d345-4c21-997c-3a4c3f897e4a)

Confirmação do pagamento via cartão

![image](https://github.com/user-attachments/assets/855f2e29-0286-4e98-84fc-5f00a1e99b07)

### Tela Rastreio
Permite a visualização do número do pedido, e orientação e alerta de quando o pedido estiver pronto para retirada

![image](https://github.com/user-attachments/assets/df9f871b-a9fb-4683-a084-1e4ffa0e5b27)

Pronto para Retirada

![image](https://github.com/user-attachments/assets/a65e7180-4056-4023-81e8-418cf42b6380)

### Tela de Finalização do Pedido
Sinaliza a conclusão do serviço

![image](https://github.com/user-attachments/assets/cb022e5d-4e50-4298-8d99-bc51c6e1f293)

## Imagens das telas -- Vendedor

### Tela inicial
Permite a visualização das configurações gerais do vendedor (visualizar pedido, configuração do cardápio e relatório de vendas)

![image](https://github.com/user-attachments/assets/3effb92b-29e4-4b49-a04d-064625713c37)

### Tela de Visualização dos pedidos
Permite o vendedor visualizar todos os pedidos realizados pelos seus clientes, com informações do número do pedido, e status

![image](https://github.com/user-attachments/assets/079d8bf7-5b89-4766-bb7e-891c3b98ae97)

### Tela de Configuração do Cardápio
Local onde viabiliza ao vendedor a edição, criação e exclusão de alimentos e seus respectivos códigos

![image](https://github.com/user-attachments/assets/76b380ad-276e-4aee-a7b2-71cfb2db720b)

### Tela de Configuração de Vendas
Viabiliza o controle estatístico de vendas e lucros por data

![image](https://github.com/user-attachments/assets/1acceef8-9cc8-4014-82bb-f87d00eb0ab4)

