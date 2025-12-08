# Estrutura de Pastas do Projeto

Este documento descreve a organização das pastas do projeto seguindo as boas práticas do Angular.

## 📁 Estrutura Principal

```
src/
├── app/
│   ├── core/               # Módulo Core - Serviços Singleton
│   │   ├── guards/         # Guards de autenticação e autorização
│   │   ├── interceptors/   # Interceptors HTTP
│   │   ├── services/       # Serviços globais da aplicação
│   │   ├── models/         # Interfaces e models do core
│   │   └── constants/      # Constantes globais
│   │
│   ├── shared/             # Módulo Shared - Componentes Reutilizáveis
│   │   ├── components/     # Componentes compartilhados
│   │   ├── directives/     # Diretivas customizadas
│   │   ├── pipes/          # Pipes customizados
│   │   └── models/         # Interfaces e models compartilhados
│   │
│   ├── features/           # Módulos de Funcionalidades
│   │   └── [feature-name]/ # Cada funcionalidade tem sua própria pasta
│   │       ├── components/ # Componentes específicos da feature
│   │       ├── services/   # Serviços específicos da feature
│   │       └── models/     # Models específicos da feature
│   │
│   └── layouts/            # Layouts da Aplicação
│       ├── header/         # Cabeçalho
│       ├── footer/         # Rodapé
│       └── sidebar/        # Barra lateral
│
├── assets/                 # Recursos Estáticos
│   ├── images/             # Imagens
│   ├── icons/              # Ícones
│   └── fonts/              # Fontes customizadas
│
└── environments/           # Configurações de Ambiente
    ├── environment.ts      # Ambiente de desenvolvimento
    └── environment.prod.ts # Ambiente de produção
```

## 📝 Descrição das Pastas

### Core (`app/core/`)
Contém serviços singleton, guards, interceptors e outros recursos que devem ser carregados uma única vez na aplicação.

- **guards/**: Implementações de guards para proteção de rotas
- **interceptors/**: Interceptors HTTP para manipulação de requisições/respostas
- **services/**: Serviços globais (autenticação, API, etc.)
- **models/**: Interfaces e tipos TypeScript do core
- **constants/**: Constantes e configurações globais

### Shared (`app/shared/`)
Módulo para componentes, diretivas e pipes que são compartilhados em várias partes da aplicação.

- **components/**: Componentes reutilizáveis (botões, cards, modals, etc.)
- **directives/**: Diretivas customizadas
- **pipes/**: Pipes customizados para formatação de dados
- **models/**: Interfaces compartilhadas

### Features (`app/features/`)
Cada funcionalidade da aplicação deve ter sua própria pasta com componentes, serviços e models específicos.

Exemplo de estrutura:
```
features/
└── user-management/
    ├── components/
    ├── services/
    ├── models/
    └── user-management.routes.ts
```

### Layouts (`app/layouts/`)
Componentes de layout que estruturam as páginas da aplicação (header, footer, sidebar, etc.).

### Assets (`assets/`)
Recursos estáticos como imagens, ícones e fontes.

### Environments (`environments/`)
Configurações específicas para diferentes ambientes (desenvolvimento, produção, etc.).

## 🎯 Boas Práticas

1. **Lazy Loading**: Use lazy loading para módulos de features
2. **Standalone Components**: Utilize standalone components quando apropriado (Angular 14+)
3. **Services**: Mantenha services no core para serviços singleton
4. **Componentes**: Componentes específicos de features devem ficar em `features/`, componentes reutilizáveis em `shared/`
5. **Naming Convention**: Use kebab-case para nomes de arquivos e pastas
6. **One File, One Purpose**: Cada arquivo deve ter uma única responsabilidade

## 📚 Referências

- [Angular Style Guide](https://angular.dev/style-guide)
- [Angular Best Practices](https://angular.dev/best-practices)

