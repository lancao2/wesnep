# (AR) Documento de Análise de Requisitos
**Projeto:** Plataforma de Fotografia e Desafios para Eventos
**Plataforma Base:** Web App (Next.js / Mobile-First)
**Data:** 30 de Agosto de 2026 - Versão 1

## 1. Visão Geral 
A cobertura fotográfica tradicional em eventos costuma ser limitada ao olhar do fotógrafo profissional, não captando totalmente a visão autêntica, imersiva e descentralizada dos convidados. Além disso, as fotos espontâneas tiradas por eles frequentemente se perdem em redes sociais ou grupos de mensagens, dificultando o acesso do anfitrião. Para resolver esse problema e gerar alto engajamento, propomos a criação de uma plataforma interativa baseada em "Desafios Fotográficos Gamificados". O anfitrião criará o seu evento e receberá um QR Code para espalhar no local (mesas, totens, telões). Sem precisar baixar aplicativos ou criar contas, os convidados escaneiam o QR Code, recebem missões específicas (ex.: "Tire uma foto dos noivos se beijando", "Selfie com o bolo") e as enviam para um álbum digital centralizado, resultando em memórias únicas e diversificadas para quem está promovendo a festa.

## 2. Objetivos do Projeto e Resultados Esperados 
O objetivo principal é desenvolver um sistema interativo e responsivo que gamifique o registro fotográfico de eventos, facilitando o recebimento centralizado de fotos e aliviando a frustração da perda de momentos valiosos.

**2.1. Objetivos Específicos**
- **Engajamento Gamificado:** Transformar os convidados de espectadores passivos em fotógrafos engajados no evento.
- **Identificação Simplificada (Frictionless):** Possibilitar a captura de imagens sem exigir download de app, senhas ou criação de conta (o convidado informará apenas o seu nome para identificação no álbum).
- **Centralização de Memórias:** Consolidar todas as imagens em uma galeria única exclusiva para os anfitriões.
- **Customização por Tema:** Entregar desafios que façam sentido para o tipo de evento (casamento, aniversário, formatura).

**2.2. Economias e Retornos (ROI)**
- **Curto Prazo (Imediato):** Aumento orgânico das interações da festa, entregando diversão extra e diversificação dos registros para o anfitrião, sem custo de dezenas de fotógrafos secundários.
- **Médio Prazo:** O modelo funciona como um viral natural; convidados que usaram a plataforma tendem a se converter em usuários/anfitriões em seus próprios eventos.
- **Longo Prazo:** Possibilidade de comercialização de planos *Premium* (eventos maiores, personalização do álbum, remoção de marca d'água, downloads em alta resolução).

## 3. Definição de Escopo e Requisitos Funcionais (RF) 
O Produto Mínimo Viável (MVP) entregará a gestão do anfitrião, geração do QR Code e a experiência fluida da câmera para o convidado.

- **RF01 - Gestão do Anfitrião:** Capacidade de criar conta (Signup), fazer Login e gerenciar perfil e credenciais.
- **RF02 - Criação de Evento e Geração de Código:** O anfitrião deve ser capaz de criar um evento (definindo tipo, data e nome) e o sistema gerará automaticamente um Link Público e um QR Code para impressão.
- **RF03 - Distribuição de Desafios (Convidados):** Ao abrir o link do QR Code, o sistema sorteará um desafio fotográfico temático da base de dados e o apresentará ao convidado de forma atrativa.
- **RF04 - Captura com Identificação Simples:** Interface para o convidado informar seu nome e abrir a câmera diretamente no navegador mobile (ou fazer upload da galeria), sem precisar criar uma conta com e-mail/senha.
- **RF05 - Recebimento de Imagens:** Processamento e upload assíncrono das imagens capturadas associando-as ao evento correto via Token URL.
- **RF06 - Galeria Digital:** Um painel/dashboard onde o anfitrião tem acesso à grade de todas as fotos aprovadas e enviadas por seus convidados.

## 4. Regras de Negócio (RN) 
- **RN01 - Acesso Restrito a Fotos:** Um convidado só pode ver a sua câmera e o seu desafio; não tem permissão para visualizar as fotos enviadas por outros convidados. O acesso à galeria completa é exclusividade da conta do Anfitrião logado.
- **RN02 - Moderação de Conteúdo (Convidados):** Como os convidados apenas informam o nome e não possuem contas gerenciáveis, se um upload quebrar regras (ex: foto imprópria), o anfitrião poderá excluir a foto manualmente de dentro de sua galeria.
- **RN03 - Janela de Validade do Evento:** O QR code do evento ficará ativo por um tempo determinado (ex.: 24 horas após a data marcada do evento). Após isso, o link será bloqueado para novos envios.
- **RN04 - Lógica de Desafios:** O sistema distribuirá desafios de forma balanceada para evitar que metade da festa receba a missão "tire foto do bolo".

## 5. Perfis de Usuário (Atores do Sistema) 
- **Anfitrião (Perfil Autenticado):** Conta com senha. Tem autorização global sobre seu evento, baixa as fotos, expulsa/apaga fotos indesejadas e cria eventos.
- **Convidado (Usuário Não Autenticado):** Não possui conta com e-mail e senha. Interage através da URL do QR Code informando apenas o seu nome. O escopo é limitado à visualização da "missão", da tela da câmera e ao envio da imagem correspondente.

## 6. Requisitos Não-Funcionais (RNF) 
- **RNF01 - Usabilidade Mobile (Fricção Zero):** O portal do convidado deve carregar quase instantaneamente e agir como um Web App (PWA ou Mobile First), oferecendo a câmera do celular com a máxima facilidade.
- **RNF02 - Escalabilidade (Concorrência):** A infraestrutura deve suportar que dezenas de convidados façam upload de fotos ao mesmo tempo (picos de requisição nos horários de festa) sem derrubar o sistema. 
- **RNF03 - Arquitetura Tecnológica e Nuvem:** Front-end/Back-end em Next.js (App Router), estilização com Tailwind CSS focada na estética Glassmorphism (visual moderno e premium da Apple). Banco de dados MySQL modelado com Prisma ORM. 
- **RNF04 - Otimização de Storage:** O sistema deverá aplicar compressão de imagem (client-side ou server-side) antes do armazenamento final para diminuir o custo do Storage e aumentar a velocidade de upload, sem perdas substanciais de visualização.

## 7. Critérios de Aceitação e Homologação (UAT) 
- **Teste de Fricção Reduzida:** Qualquer pessoa com um smartphone deve conseguir escanear o QR Code, informar o próprio nome e enviar uma imagem rapidamente (sem fornecer e-mail, telefone ou criar senhas).
- **Teste de Estresse Simultâneo (Load Testing):** Simulação de 50 a 100 requisições simultâneas de upload de imagens (5MB a 10MB) sem erro 500 no backend.

## 8. Evolução do Produto (Melhorias Futuras - Pós-MVP) 
- **Live Slideshow (Telão Interativo):** Funcionalidade para conectar uma TV ou projetor na festa que atualiza e exibe as fotos em tempo real assim que os convidados as enviam.
- **Missões Customizáveis:** Permitir que anfitriões criem desafios manuais (ex.: "Tire uma foto com a avó Maria").
- **IA Moderadora (NSFW):** Ferramenta automática que bloqueia fotos de cunho pornográfico ou violento (NSFW) antes delas entrarem no álbum do evento.
- **Filtros Personalizados:** Opção para inserir molduras, stickers e textos sobrepostos nas fotos enviadas pelos convidados.

## 9. Termos de Aceite e Assinaturas 

Declaramos que o escopo definido neste Documento de Análise de Requisitos (AR) foi lido, compreendido e aprovado por todas as partes envolvidas. Alterações nestes requisitos após a assinatura poderão impactar o cronograma e deverão ser renegociadas com a liderança técnica.

Nova Iguaçu, RJ, 30 de Agosto de 2026.

___________________________________________________
Stakeholder / Representante do Produto

___________________________________________________
**Alex Lanção - Engenheiro de Software (Autor/Líder Técnico)**

