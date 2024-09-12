# Modelagem de negócio e prototipação

## Modelo de Domínio

![image](https://github.com/user-attachments/assets/a0422b48-46f5-4f57-82c4-915a3855877f)

A modelagem foi realizada através da modificação de um modelo existente de E-commerce para carrinho de compras. A maior parte foi definida utilizando o modelo original, porém foi necessário adicionar novos tipos de usuário: um para cliente e outro para administrador, visto que no diagrama de casos de uso existiam dois atores. Outras classes adicionadas também foram baseadas em casos de uso, como a classe 'Relatório', baseada no caso de uso 'Gerar relatórios de vendas'. A classe 'Produto' do modelo original foi alterada para 'Alimento', uma vez que o sistema é voltado para vendas exclusivamente de produtos alimentícios. Algumas associações também foram criadas, como a de cadastro entre administrador e alimento, baseada nos casos de uso 'Cadastrar produtos' e 'Configurar sistema (preços, formas de pagamento)'. A associação de gerenciamento entre administrador e pedido foi baseada nos casos de uso 'Visualizar pedidos' e 'Alterar status do pedido', assim como a associação de geração entre administrador e relatório, baseada no caso de uso 'Gerar relatórios de vendas'.

## Prototipação

### Link de acesso ao figma
![Figma](https://www.figma.com/proto/4gYSxrNGKGTtZExPWBH77u/FIGMA-DESENVOLVIMENTO-DE-SISTEMAS?node-id=3-1345&node-type=canvas&t=dLj3DHTin7v79INM-1&scaling=scale-down&content-scaling=fixed&page-id=0%3A1)