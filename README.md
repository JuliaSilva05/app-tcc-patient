# app-tcc-patient

Aplicativo móvel desenvolvido para o Trabalho de Conclusão de Curso **Software de Apoio à Terapia de Pessoas com Afasia de Broca**, do curso de Ciência da Computação da Universidade Católica de Pernambuco (UNICAP).

## Sobre o projeto

Este repositório contém o aplicativo destinado a pessoas com afasia de Broca, desenvolvido para apoiar a realização remota de atividades propostas por fonoaudiólogos.

A ferramenta tem como finalidade complementar o acompanhamento terapêutico, permitindo que pacientes realizem exercícios fora das sessões presenciais.

O aplicativo faz parte de um sistema composto por dois aplicativos móveis e um backend compartilhado.

## Tecnologias utilizadas

- **React Native:** desenvolvimento do aplicativo móvel.
- **TypeScript:** linguagem utilizada na implementação.
- **Expo:** ferramentas de desenvolvimento e execução.
- **Expo Router:** organização da navegação entre telas.
- **NativeWind:** estilização das interfaces.
- **Node.js, MongoDB e Cloudflare R2:** tecnologias utilizadas pelos serviços de backend e armazenamento.

## Funcionalidades

O aplicativo contempla:

- Cadastro e autenticação de pacientes.
- Recebimento e gerenciamento de solicitações de vínculo enviadas por fonoaudiólogos.
- Visualização de atividades atribuídas.
- Apresentação de questões com textos, imagens e dicas.
- Recursos de reprodução de instruções por síntese de voz.
- Registro de respostas orais durante as atividades.
- Identificação dos estados das atividades.

Alguns recursos ainda estão em desenvolvimento, incluindo o aperfeiçoamento da navegação entre múltiplas questões com gravação contínua, funcionalidades de perfil e melhorias de acessibilidade e usabilidade.

## Instalação e execução

### Pré-requisitos

- Node.js e npm.
- Ambiente Expo configurado.
- Dispositivo Android para os testes.
- Backend da aplicação configurado e acessível.

### Executando localmente

Clone o repositório:

```bash
git clone https://github.com/JuliaSilva05/app-tcc-patient.git
cd app-tcc-patient
```

Instale as dependências:

```bash
npm install
```

Inicie o projeto:

```bash
npx expo start
```

Siga as instruções exibidas no terminal para abrir o aplicativo em um ambiente compatível com a versão do Expo utilizada.

O aplicativo depende da comunicação com o backend. Portanto, antes de testar funcionalidades que utilizam dados remotos, verifique se o endereço da API está configurado corretamente e acessível pelo dispositivo.

Os testes realizados durante o desenvolvimento acadêmico foram concentrados em um dispositivo Android.

## Repositórios relacionados

- [Backend da aplicação](https://github.com/JuliaSilva05/app-tcc-api)
- [Aplicativo dos fonoaudiólogos](https://github.com/JuliaSilva05/app-tcc-therapist)

## Estado do projeto

Este aplicativo constitui uma versão inicial de uma ferramenta de apoio à terapia de pessoas com afasia de Broca. Algumas funcionalidades ainda precisam ser concluídas ou aperfeiçoadas.

Também são necessárias avaliações de usabilidade e acessibilidade com usuários representativos e estudos para verificar sua adequação ao contexto terapêutico.

O aplicativo não substitui o acompanhamento de um profissional de Fonoaudiologia e não possui eficácia clínica validada.

## Autoria

**Júlia Silva Souto**

Trabalho de Conclusão de Curso — Ciência da Computação  
Universidade Católica de Pernambuco (UNICAP), 2026.
