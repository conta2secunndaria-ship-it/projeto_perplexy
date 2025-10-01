# Projeto Perplexy - Sistema de Catálogo Técnico Interativo

## 📋 Visão Geral

Sistema web completo para seleção de produtos técnicos da Qualitec Instrumentos de Medição, permitindo que usuários identifiquem itens necessários através de filtros personalizados e gerem PDFs técnicos completos.

## 🎯 Objetivos

- **Facilitar a seleção correta de produtos** através de filtros técnicos específicos
- **Reduzir erros no processo de solicitação** com interface intuitiva
- **Gerar documentação técnica completa** em formato PDF
- **Atender diferentes perfis de usuários** (técnicos experientes e compradores iniciantes)

## 👥 Público-Alvo

- **Compradores experientes**: Conhecem produtos e especificações técnicas
- **Compradores administrativos**: Precisam de interface simples para solicitar produtos ao setor técnico

## 🚀 Funcionalidades Principais

### ✅ MVP (Versão 1.0)
- [x] Login/autenticação por CNPJ
- [x] Catálogo com 7 categorias de produtos
- [x] Sistema de filtros específicos por produto
- [x] Carrinho de seleção com controle de quantidades
- [x] Geração de PDF técnico ilimitado
- [x] Download e envio de PDF por e-mail
- [x] Histórico de compras do usuário

### 🔄 Fase 2 (Futuro)
- [ ] Filtros avançados e busca full-text
- [ ] Painel administrativo completo
- [ ] Validação automática de CNPJ
- [ ] Sistema de logs e alertas
- [ ] Autocomplete e sugestões sofisticadas

## 📦 Categorias de Produtos

1. **Transmissores de Pressão**
2. **Manômetros**
3. **Válvulas Globo**
4. **Válvulas Criogênicas**
5. **Reguladores de Pressão**
6. **Anéis O-Ring**
7. **Parafusos**

## 🏗️ Arquitetura do Sistema

### Frontend (React)
- Interface responsiva e intuitiva
- Persistência local com sincronização backend
- Componentes modulares reutilizáveis

### Backend (Node.js + Express)
- API REST completa
- Autenticação JWT
- Geração de PDF server-side
- Serviço de e-mail integrado

### Banco de Dados (MySQL)
- Usuários e empresas (CNPJ)
- Catálogo de produtos e filtros
- Histórico de seleções
- Metadados de PDFs gerados

### Serviços Auxiliares
- **Gerador de PDF**: wkhtmltopdf/Puppeteer
- **E-mail**: SMTP/SendGrid/SES
- **Armazenamento**: Sistema de arquivos/S3

## 🛠️ Tecnologias Utilizadas

### Frontend
- React 18+
- React Router
- Axios
- Material-UI / Styled Components
- LocalStorage para persistência

### Backend  
- Node.js
- Express.js
- MySQL2
- JWT para autenticação
- Multer para uploads
- Nodemailer para e-mails
- wkhtmltopdf para PDFs

### DevOps
- Docker e Docker Compose
- CI/CD com GitHub Actions
- Nginx para proxy reverso

## 🚀 Como Executar

### Pré-requisitos
- Node.js >= 18.0.0
- MySQL >= 8.0
- Docker (opcional)

### Instalação Local

1. **Clone o repositório**
```bash
git clone https://github.com/conta2secunndaria-ship-it/projeto_perplexy.git
cd projeto_perplexy
```

2. **Instale as dependências**
```bash
npm install
cd frontend && npm install
cd ../backend && npm install
```

3. **Configure o banco de dados**
```bash
# Copie o arquivo de exemplo
cp .env.example .env

# Configure as variáveis no arquivo .env
# DB_HOST, DB_USER, DB_PASSWORD, DB_NAME
```

4. **Execute as migrações**
```bash
cd database
mysql -u root -p < schema.sql
```

5. **Inicie o projeto**
```bash
# Na raiz do projeto
npm run dev
```

### Usando Docker

```bash
# Subir todos os serviços
docker-compose up -d

# Acessar aplicação
http://localhost:3000
```

## 📊 Estrutura de Diretórios

```
projeto_perplexy/
├── 📁 frontend/           # Interface do usuário (React)
├── 📁 backend/            # API servidor (Node.js)
├── 📁 database/           # Scripts SQL e migrações
├── 📁 docs/               # Documentação técnica
├── 📁 tests/              # Testes automatizados
├── 📄 docker-compose.yml  # Configuração Docker
├── 📄 package.json        # Dependências do projeto
└── 📄 README.md           # Este arquivo
```

## 🔧 Scripts Disponíveis

```bash
# Desenvolvimento
npm run dev              # Frontend + Backend simultâneo
npm run dev:frontend     # Apenas frontend
npm run dev:backend      # Apenas backend

# Build de produção
npm run build           # Build completo
npm run build:frontend  # Build do frontend
npm run build:backend   # Build do backend

# Testes
npm test               # Executar todos os testes
npm run test:frontend  # Testes do frontend
npm run test:backend   # Testes do backend
```

## 📈 Requisitos de Performance

- **Usuários simultâneos**: até 30 sem degradação
- **Tempo de geração de PDF**: < 10 segundos
- **Uptime**: 99.9%
- **Responsividade**: Mobile, Tablet e Desktop

## 🔐 Segurança

- ✅ Comunicação HTTPS obrigatória
- ✅ Autenticação JWT com expiração
- ✅ Validação de entrada em todas as rotas
- ✅ Rate limiting para APIs
- ✅ Sanitização de dados
- ✅ Logs de auditoria por CNPJ

## 📋 Roadmap

### Q4 2025
- [x] MVP completo
- [x] Testes de carga
- [x] Deploy em produção

### Q1 2026
- [ ] Painel administrativo
- [ ] Sistema de relatórios
- [ ] Integração com ERP

### Q2 2026
- [ ] Mobile app (React Native)
- [ ] API pública
- [ ] Integrações terceiros

## 🤝 Contribuição

1. Fork o projeto
2. Crie uma branch para sua feature (`git checkout -b feature/AmazingFeature`)
3. Commit suas mudanças (`git commit -m 'Add some AmazingFeature'`)
4. Push para a branch (`git push origin feature/AmazingFeature`)
5. Abra um Pull Request

## 📄 Licença

Este projeto está sob a licença MIT. Veja o arquivo `LICENSE` para mais detalhes.

## 📞 Contato

**QUALITEC Instrumentos de Medição**
- 📧 E-mail: contato@qualitec.com.br
- 🌐 Website: https://www.qualitec.com.br
- 📱 Telefone: (11) 1234-5678

---

**Desenvolvido com ❤️ pela equipe QUALITEC**