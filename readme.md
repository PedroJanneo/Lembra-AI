# LembrAI

Plataforma de gestão de lembretes de cobrança, com notificações via WhatsApp (Twilio) e pagamentos online (Stripe).

## Problema resolvido

Sabe quando você paga algo para um amigo durante um passeio e ouve um "depois te pago"? No LembrAI, você registra o nome do amigo, o que ele deve, a data e o valor. Ele recebe no WhatsApp uma mensagem automática sobre a cobrança, com o link de pagamento do Stripe.

## Telas

![Tela do LembrAI](./images/lembrAi.png)

![Outra tela do LembrAI](./images/lembrAi2.png)

## Funcionalidades

- Cadastro, edição e remoção de lembretes de cobrança
- Envio automático de mensagens via WhatsApp para o devedor
- Geração de link de pagamento Stripe para cada lembrete
- Visualização dos lembretes e de seus status (pendente/concluído)

## Tecnologias

- **Backend:** Java 21, Spring Boot, JPA, MySQL
- **Frontend:** HTML e Tailwind CSS
- **Integrações:** Twilio (WhatsApp) e Stripe (pagamentos)

## Estrutura do projeto

| Arquivo | Responsabilidade |
|---|---|
| [`Lembrete.java`](lembrai/src/main/java/com/lembrai/model/Lembrete.java) | Entidade principal do lembrete |
| [`LembreteController.java`](lembrai/src/main/java/com/lembrai/controller/LembreteController.java) | API REST de lembretes |
| [`PagamentoController.java`](lembrai/src/main/java/com/lembrai/controller/PagamentoController.java) | API REST de pagamentos (Stripe) |
| [`TwilioService.java`](lembrai/src/main/java/com/lembrai/services/TwilioService.java) | Envio de mensagens via WhatsApp |
| [`application.properties`](lembrai/src/main/resources/application.properties) | Configurações do projeto |
| [`index.html`](lembrai/src/main/java/com/lembrai/view/index.html) | Interface web |

## Como executar

### Pré-requisitos

- Java 21
- MySQL
- Conta no Twilio com acesso ao WhatsApp (no sandbox, o destinatário precisa entrar nele antes de receber mensagens)
- Conta no Stripe (use as chaves de teste durante o desenvolvimento)

### Passo a passo

1. Clone o repositório e entre na pasta do backend:
    ```sh
    git clone https://github.com/PedroJanneo/Lembra-AI
    cd Lembra-AI/lembrai
    ```
2. Configure o banco, o Twilio e o Stripe em `src/main/resources/application.properties` (veja [Configuração](#configuração)).
3. Instale as dependências:
    ```sh
    ./mvnw clean install
    ```
4. Inicie o backend:
    ```sh
    ./mvnw spring-boot:run
    ```
    No Windows, use `mvnw.cmd` no lugar de `./mvnw`.
5. Abra `src/main/java/com/lembrai/view/index.html` em um servidor local (ex.: Live Server do VS Code).

## Configuração

No `application.properties`, informe:

- **MySQL:** URL, usuário e senha do banco
- **Twilio:** credenciais da conta
- **Stripe:** chaves da API e URL de compra

> **Atenção:** não faça commit de senhas ou chaves reais. Prefira variáveis de ambiente, por exemplo:
>
> ```properties
> spring.datasource.password=${DB_PASSWORD}
> ```

## Testes

O projeto tem um teste de contexto em [`LembraiApplicationTests`](lembrai/src/test/java/com/lembrai/LembraiApplicationTests.java). Para rodar, dentro da pasta `lembrai`:

```sh
./mvnw test
```

## Licença

Projeto para fins educacionais.

---

Dúvidas ou sugestões? Abra uma issue!
