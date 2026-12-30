# Semana 8 | Mostre / Conte a História

**Autor:** Fabiano Faria de Resende

**Trilha:** Fluência Geral em IA

**Tarefa:** Mostre / Conte a História (8.1)

**Projeto demonstrado:** Portfólio Profissional V2

**Estado:** README preparado; vídeo demonstrativo concluído e disponível no Google Drive; submissão FlyRank pendente.

## 1. Visão geral

Este projeto apresenta meu portfólio profissional, com foco em desenvolvimento frontend, inteligência artificial aplicada e automação. Foi preparado para apresentar projetos, explicar minha forma de trabalhar e facilitar o contato de pessoas interessadas no meu trabalho.

A versão V2 foi criada como implantação independente para preservar os endereços e as evidências das versões anteriores.

**Aplicação pública:** [Portfólio V2](https://fabiano-resende-portifolio-v2.netlify.app/)

## 2. Para quem é

- Avaliadores da FlyRank que desejam verificar uma aplicação real.
- Recrutadores e profissionais interessados em meus projetos.
- Desenvolvedores que desejam entender a estrutura e reproduzir o site estático.

## 3. Funcionalidades

- Página de apresentação profissional com navegação por seções.
- Área de projetos selecionados e links para trabalhos.
- Links para currículo, estudo de caso, GitHub, LinkedIn e agendamento.
- Formulário de contato processado pelo Netlify Forms.
- Página de agradecimento após o envio.
- Notificações por e-mail configuradas para novas submissões.
- Metadados Open Graph, título, descrição e favicon SVG.
- Web Analytics da Netlify para acompanhamento de acessos.

## 4. Tecnologias e serviços

- HTML5, CSS e JavaScript.
- Netlify para hospedagem HTTPS e formulários.
- Netlify Web Analytics para estatísticas de acesso.
- Depurador de Compartilhamento da Meta para avaliação dos metadados sociais.

## 5. Arquitetura simplificada

```text
portfolio-v2/
├── index.html                 # Página principal e formulário
├── obrigado.html              # Página de confirmação
├── styles.css                 # Estilos e responsividade
├── script.js                  # Comportamentos no navegador
├── favicon.svg                # Identidade visual FR
├── robots.txt                 # Orientação de rastreamento
├── _headers                   # Configurações de cabeçalhos
└── assets/
    ├── documents/            # Currículo e estudo de caso
    └── images/               # Imagem de compartilhamento
```

**Fluxo principal:** navegador → página estática na Netlify → formulário Netlify Forms → registro da submissão → página de agradecimento; uma notificação separada pode ser encaminhada por e-mail.

## 6. Como reproduzir localmente

### Código-fonte

Os arquivos necessários para reproduzir o portfólio
estão disponíveis na pasta `portfolio-v2/`
deste repositório.

A pasta contém HTML, CSS, JavaScript, favicon,
configurações da Netlify e recursos utilizados
pela aplicação.

Para executar localmente, entre na pasta
`portfolio-v2/` e siga as instruções abaixo.

O formulário Netlify Forms depende da configuração
de hospedagem e não funciona com o servidor
HTTP simples do Python.

### Pré-requisitos

- Navegador moderno.
- Python 3, caso queira servir o site por HTTP local.
- Uma cópia completa da pasta `portfolio-v2`, incluindo `assets`.

### Passos

1. Coloque os arquivos da aplicação em uma pasta local.
2. Abra um terminal nessa pasta.
3. Execute:

```powershell
py -m http.server 8000 --bind 127.0.0.1
```

4. Abra [o servidor local](http://127.0.0.1:8000/) no navegador.
5. Para conferir a página de agradecimento, abra [a página local de confirmação](http://127.0.0.1:8000/obrigado.html).
6. Para encerrar o servidor, pressione `Ctrl + C` no terminal.

**Limitação do ambiente local:** o servidor HTTP simples do Python não processa o método `POST` do formulário. O recebimento real depende da implantação e da configuração do Netlify Forms.

### Reproduzir a hospedagem

Para obter o mesmo fluxo de contato, publique os arquivos em um projeto Netlify com detecção de formulários habilitada. Após ativar a detecção, faça uma nova implantação e confirme o formulário no painel antes de testar uma única submissão. A configuração de notificações por e-mail é uma etapa separada.

Os endereços absolutos de Open Graph precisam ser atualizados para o domínio real de uma eventual nova implantação.

## 7. Exemplos de uso

### Exemplo A: conhecer os projetos

1. Abra a página principal.
2. Utilize o menu **Projetos**.
3. Leia os estudos apresentados e abra os links de demonstração ou implementação.

### Exemplo B: entrar em contato

1. Acesse **Contato**.
2. Preencha nome, e-mail e mensagem.
3. Envie uma única vez.
4. Observe a página de agradecimento.
5. No ambiente administrado pelo responsável, confira a submissão no Netlify Forms e a notificação por e-mail.

**Privacidade:** não mostrar mensagens reais de visitantes ou dados pessoais durante a gravação pública.

### Exemplo C: verificar a identidade social

Abra a página pública e confira os metadados no código-fonte. A imagem social está em [imagem Open Graph](https://fabiano-resende-portifolio-v2.netlify.app/assets/images/og-portifolio-fabiano.png).

## 8. Avaliações e resultados observados

Os registros da etapa FL-10 documentaram:

| Verificação | Resultado registrado |
|---|---|
| Portfólio público em HTTPS | Validado |
| Formulário Netlify | Submissão armazenada em teste |
| Página de agradecimento | Validada |
| Notificação por e-mail | Recebida em teste |
| Open Graph | Metadados reconhecidos pelo Depurador Meta (HTTP 200) |
| Favicon FR | Acessível no endereço público |
| Títulos | Página principal e agradecimento conferidos |
| Celular físico | Funcionamento confirmado no teste realizado |

**Leitura pontual do Web Analytics (24 horas):** 23 visualizações de página, 19 visitantes únicos e 4 MB de largura de banda. Esses valores não representam uma tendência ou projeção de audiência.

O painel de faturamento mostrou plano Grátis e nenhuma cobrança identificada nas capturas consultadas. Isso não garante ausência de cobranças futuras de serviços adicionais.

## 9. Decisão de design

**Preservar versões anteriores e criar uma V2 independente.** Essa decisão manteve os endereços já utilizados nas entregas da FlyRank e permitiu comparar a evolução do portfólio sem substituir a versão auditada anteriormente.

## 10. Limitações conhecidas

1. A prévia com imagem no WhatsApp não foi confirmada nos testes relatados, embora o Depurador Meta tenha reconhecido a imagem e os metadados.
2. O portal do distintivo de graduado FlyRank estava indisponível na última verificação. O distintivo e seu link oficial de verificação não foram instalados.
3. O envio do formulário não pode ser validado com o servidor HTTP simples local; requer Netlify Forms.
4. Os resultados de Analytics são uma fotografia de um período, não garantia de tráfego.
5. Testes adicionais de acessibilidade com tecnologias assistivas e em mais dispositivos continuam recomendados.

## 11. Transparência sobre o uso de IA

Utilizei assistentes de IA, incluindo o Microsoft Copilot, como apoio para planejar etapas, revisar explicações, investigar erros e organizar documentação. As decisões de publicação, os testes no navegador e celular, a conferência das submissões no painel Netlify e a seleção das evidências foram acompanhados e verificados por mim. Não apresento respostas da IA como substitutas de testes reais.

## 12. Demonstração em vídeo

**Estado:** gravada, revisada e publicada no Google Drive.

**Duração:** 3 minutos e 13 segundos.

**Formato:** MP4, com demonstração real do portfólio e narração.

**Link do vídeo:** [Assistir à demonstração do Portfólio V2](https://drive.google.com/file/d/1U0jE1_k_Qbb4cGmA5AREjscN0QjE9alY/view?usp=drive_link)

**Link da publicação no tópico de apresentação:** pendente.

## 13. Evidências e referências internas

O histórico técnico da FL-10 está documentado em `RELATORIO_FL10.md`, com oito capturas de evidências organizadas em `PROOFS/FL-10/` na área de trabalho anterior. Esses arquivos não foram automaticamente copiados para esta pasta da Semana 8.

O projeto de impacto da trilha de Fluência Geral em IA foi aprovado anteriormente e estabeleceu um plano para continuar adicionando estudos de caso ao portfólio. A V2 é usada nesta demonstração por oferecer funcionalidades públicas verificáveis.

## 14. Checklist para entrega

- [x] README com objetivo, público, arquitetura e instruções de execução.
- [x] Exemplos de uso e resultados observados documentados.
- [x] Decisão de design e limitações descritas.
- [x] Declaração transparente sobre o uso de IA.
- [ ] Conferir todos os links e instruções antes da entrega.
- [x] Gravar demonstração real narrada de 3 a 5 minutos.
- [x] Publicar o vídeo e disponibilizar URL acessível.
- [ ] Publicar README e vídeo no tópico solicitado.
- [ ] Registrar a submissão na FlyRank e verificar o status.

---

**Princípio:** mostrar o que funciona, explicar como foi feito e reconhecer honestamente o que ainda não foi resolvido.
