# Gateway Raspberry Pi · Telemetria em Node.js

**Protótipo de integração entre sensores e uma API Laravel.** O gateway recebe medições de temperatura e luminosidade por HTTP e encaminha o identificador do sensor e o valor da leitura à aplicação de destino.

## Contexto

Desenvolvido por Alexandre Vianna em 2019 para testar um gateway Node.js em um Raspberry Pi, no cenário de uma casa inteligente. A proposta era oferecer uma interface leve para clientes de telemetria e concentrar em um processo intermediário o envio das medições à API.

## Arquitetura

```mermaid
flowchart LR
    A[Cliente de telemetria] -->|POST com ID e valor| B[Gateway Node.js no Raspberry Pi]
    B -->|Requisição Axios| C[API Laravel]
```

| Rota no gateway | Campos recebidos | Rota na API de destino |
| --- | --- | --- |
| `POST /raspberry/api/temperatures/` | `thermometer_id` e `value` | `POST /api/temperatures/` |
| `POST /raspberry/api/luminosities/` | `sensor_id` e `value` | `POST /api/luminosities/` |

A implementação do gateway está em [`raspberry.js`](raspberry.js). As duas rotas correspondem ao serviço de exemplo em [`apirest_products`](https://github.com/AlexandreSGV/apirest_products). O repositório também reúne um exercício separado de consulta de produtos com [um servidor Express](servidor.js), [um formulário HTML](view.html) e [um cliente Axios](client.js).

## Tecnologias e aprendizados

- **Raspberry Pi e Node.js** para estruturar um ponto de integração na rede local.
- **Express e body-parser** para definir rotas e interpretar dados enviados como JSON ou formulário.
- **Axios e HTTP** para encaminhar o payload a outro serviço e observar a resposta da API de destino.
- **Integração entre serviços** para separar a coleta de telemetria do armazenamento e distinguir a confirmação de recebimento do sucesso do encaminhamento.

## Demonstração local

Instale as dependências e ajuste os destinos dos dois `axios.post` em [`raspberry.js`](raspberry.js) para a sua instância de laboratório da API Laravel. O protótipo original usa endereços fixos no código.

```bash
npm install --no-save express axios body-parser
node raspberry.js
```

Com o gateway escutando na porta `3000`, envie uma leitura fictícia usando um identificador válido na API de teste.

```bash
curl -X POST http://localhost:3000/raspberry/api/temperatures/ \
  -H 'Content-Type: application/json' \
  -d '{"thermometer_id":1,"value":23.5}'
```

A resposta HTTP do gateway é enviada assim que a requisição ao destino é iniciada. Confira o retorno no console do gateway ou o registro na API Laravel para verificar o encaminhamento de ponta a ponta.
