🏗 Portal SCTEC — Plataforma de Gestão Corporativa

O Portal SCTEC é uma plataforma web inspirada em sistemas ERP para gestão empresarial e governança de dados. Criado na trilha IA para DEVs do SENAI/SC, o projeto combina automação via APIs externas, fluxos de trabalho assistidos por IA e regras rígidas de integridade cadastral.
🔗 Acesse a aplicação: Portal Online
🎥 Demonstração em vídeo: Assista no YouTube

🧩 Módulos da Plataforma

O sistema expandiu-se de um cadastro empresarial inicial para um ecossistema completo com mais de 15 interfaces dedicadas, cobrindo toda a operação corporativa:
• Gestão e Operação: Painel principal (dashboard.html), visão geral (home.html) e módulo administrativo (admin.html).
• Comercial e Relacionamento: Controle de clientes (crm.html), catálogo (produtos.html) e fluxo comercial (pedido-de-venda.html).
• Suprimentos e Finanças: Movimentação de entrada (entrada.html), controle de saldo (estoque.html) e gestão financeira (financeiro.html).
• Cadastros e Análises: Base unificada (cadastros.html), compromissos (agenda.html), indicadores (relatorios.html) e ajustes (settings.html).

🛡️ Governança de Dados e Engenharia

• Preenchimento Inteligente via APIs: Integração direta com BrasilAPI (dados da Receita Federal por CNPJ) e ViaCEP para autocompletar endereços e razões sociais, reduzindo o esforço manual em até 80%.
• Proteção de Integridade: Bloqueio de edição em chaves identificadoras (como registro fiscal e nome empresarial), higienização de caracteres especiais e máscaras dinâmicas em tempo real.
• Motor de Importação em Lote (CSV): Leitura automatizada de planilhas com relatório de processamento, validação estrutural e descarte automático de CNPJs duplicados.
• Desenvolvimento Orientado por Especificações (Spec-Driven): Uso de especificações estruturadas de IA (.kiro/specs/), padronização de código com ESLint e suíte de testes automatizados (tests/).

🎨 Experiência do Usuário (UX/UI)

• Alternância de Tema: Suporte nativo a modo claro e escuro com memória de preferência no navegador.
• Busca Instantânea: Filtragem dinâmica em tempo real e ordenação alfanumérica para grandes volumes de registros.
• Segurança Operacional: Modais de confirmação antes de alterações críticas ou exclusões, acompanhados de alertas visuais de validação.
• Responsividade: Layout adaptável para uso fluido em computadores, tablets e smartphones.

📂 Arquitetura do Projeto

Mostrar código
Baixar SVG do diagrama

🚀 Como Executar Localmente

1. Faça o clone deste repositório em sua máquina.
2. Instale as dependências do projeto executando npm install no terminal.
3. Inicie um servidor local (como a extensão Live Server no VS Code) e abra o arquivo index.html para evitar bloqueios de CORS nas requisições às APIs.
Desenvolvido por Philippe Bretas durante o programa IA para DEVs (SENAI/SC).
