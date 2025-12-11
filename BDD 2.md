# User Story 2:

Acredita-se que um fator que motiva um usuário a voltar a consumir em um comércio é quando ele acredita estar em vantagem. Assim, agora a empresa pretende oferecer desconto de 5% aos usuários que cumulativamente apresentam as seguintes condições:

1) Não possui um desconto mais vantajoso já aplicado;
2) Cadastro completo há mais de seis meses;
3) Pelo menos uma compra realizada;
4) Estar no período entre 15 dias antes e 15 dias após seu aniversário;

# BDD 2:

**Dado** que um usuário acessa o site "http://automationpractice.com"
(a função de verificação de semana de aniversário já está implantada e rodando)

**E** não tem um desconto mais vantajoso já aplicado;

**Quando** tem sua (dataAtual - dataDeCadastro) > 179 dias;

**E** tem suas comprasConfirmadas > 0;

**E** tem o módulo(dataDeAniversario - dataAtual) < 16;

**Então** a propriedade discountApproved deve ser setada em 5%.

**E** deve ser apresentada a mensagem "As a birthday gift, you have a 5% non-cumulative discount in any purchase you complete today."
