# Skill: Generate NestJS Module

## Description

Esta skill é ativada quando o usuário solicita a criação de um novo módulo, recurso (resource), entidade ou componente de arquitetura no projeto NestJS. Ela garante que a estrutura de arquivos siga o padrão Domain-Driven Design (DDD) adaptado para o NestJS.

## Triggers

- "crie um módulo para [nome]"
- "gerar o recurso de [nome]"
- "criar crud de [nome]"
- "setup de novo módulo [nome]"

## User Inputs

Se o usuário não fornecer explicitamente, pergunte antes de gerar:

1. O nome do módulo (em formato kebab-case, ex: `order-processing`).
2. Se o módulo precisa de rotas HTTP (Controller), WebSockets (Gateway) ou apenas processamento interno (Service).

## Execution Steps

### 1. Estrutura de Arquivos

Você deve criar os seguintes arquivos dentro da pasta `src/modules/<nome-do-modulo>/`:

- `<nome>.module.ts`: Módulo central que encapsula a lógica.
- `<nome>.controller.ts`: (Se aplicável) Exposição dos endpoints REST.
- `<nome>.service.ts`: Camada de regras de negócio com o decorator `@Injectable()`.
- `dto/create-<nome>.dto.ts`: Objeto de transferência de dados para criação (com `class-validator`).
- `dto/update-<nome>.dto.ts`: Objeto de transferência de dados para atualização.

### 2. Padrões de Código (Boilerplate)

Sempre use os seguintes templates como base:

#### Módulo (`.module.ts`)

```typescript
import { Module } from '@nestjs/common';
import { {{CamelCaseName}}Service } from './{{kebab-case-name}}.service';
import { {{CamelCaseName}}Controller } from './{{kebab-case-name}}.controller';

@Module({
  controllers: [{{CamelCaseName}}Controller],
  providers: [{{CamelCaseName}}Service],
  exports: [{{CamelCaseName}}Service],
})
export class {{CamelCaseName}}Module {}
```
