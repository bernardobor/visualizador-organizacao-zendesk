# Visualizador Dinâmico de Organização - ZCLI Project

## 🚀 Projeto Zendesk com ZCLI

Este é um aplicativo Zendesk desenvolvido usando o **ZCLI (Zendesk CLI)**, a ferramenta oficial para desenvolvimento, teste e deploy de aplicativos Zendesk.

## 📋 Pré-requisitos

- **Node.js** >= 14.0.0
- **ZCLI** instalado globalmente
- **Conta Zendesk** com permissões de administrador

## 🛠️ Instalação

### 1. Instalar ZCLI
```bash
npm install -g @zendesk/zcli
```

### 2. Instalar dependências do projeto
```bash
npm install
```

### 3. Verificar instalação
```bash
zcli --version
```

## 🚀 Comandos Disponíveis

### Desenvolvimento
```bash
# Iniciar servidor de desenvolvimento
npm run dev
# ou
zcli apps:server --debug

# Iniciar servidor normal
npm start
# ou
zcli apps:server
```

### Build e Deploy
```bash
# Validar aplicativo
npm run validate
# ou
zcli apps:validate

# Fazer build do aplicativo
npm run build
# ou
zcli apps:build

# Empacotar aplicativo
npm run package
# ou
zcli apps:package

# Deploy para Zendesk
npm run deploy
# ou
zcli apps:deploy
```

### Testes
```bash
# Executar testes
npm test
# ou
zcli apps:test
```

## 📁 Estrutura do Projeto

```
visualizador-organizacao-zcli/
├── .zcli.yml              # Configuração do ZCLI
├── .gitignore             # Arquivos ignorados pelo Git
├── package.json           # Dependências e scripts npm
├── manifest.json          # Configuração do aplicativo Zendesk
├── assets/
│   └── app.html          # Arquivo principal (HTML + CSS + JS)
├── src/                   # Código fonte (se necessário)
└── README.md             # Este arquivo
```

## ⚙️ Configuração

### 1. Configurar Campos da Organização

Edite o arquivo `manifest.json` e configure os campos desejados:

```json
{
  "parameters": [
    {
      "name": "organization_fields_to_show",
      "type": "multiline",
      "required": true,
      "label": "IDs dos Campos da Organização",
      "description": "Digite os Field IDs dos campos da organização que deseja exibir (um por linha). Exemplos: name, domain_names, organization_field_12345",
      "default": "name\ndomain_names\nnotes"
    }
  ]
}
```

### 2. Configurar ZCLI

Edite o arquivo `.zcli.yml` conforme necessário:

```yaml
development:
  server_port: 4567
  debug: true
  hot_reload: true
```

## 🔧 Desenvolvimento

### Servidor de Desenvolvimento

```bash
npm run dev
```

Isso iniciará um servidor local na porta 4567 com:
- **Hot reload** automático
- **Debug mode** ativado
- **Logs detalhados** no console

### Testando Localmente

1. Acesse `http://localhost:4567`
2. Configure os campos desejados
3. Teste a funcionalidade
4. Verifique os logs no console

### Debugging

O aplicativo inclui logs detalhados:
```javascript
console.log('🚀 Inicializando aplicativo...');
console.log('📋 Dados do ticket:', ticketData);
console.log('🏢 Dados da organização:', organizationData);
```

## 📦 Deploy

### 1. Validar Aplicativo
```bash
npm run validate
```

### 2. Empacotar
```bash
npm run package
```

### 3. Deploy
```bash
npm run deploy
```

## 🎨 Funcionalidades

- **Interface Responsiva**: Design adaptável para diferentes tamanhos
- **Cores Personalizadas**: Azul e verde conforme especificado
- **Renderização Dinâmica**: Campos configuráveis pelo usuário
- **Funcionalidade de Cópia**: Botão para copiar valores
- **Tratamento de Erros**: Mensagens claras para diferentes cenários
- **Animações Suaves**: Transições e efeitos visuais

## 🔍 Campos Suportados

### Campos Nativos
- `name` - Nome da organização
- `domain_names` - Domínios associados
- `notes` - Observações
- `tags` - Tags
- `created_at` - Data de criação
- `updated_at` - Data de atualização
- `details` - Detalhes
- `external_id` - ID externo
- `shared_tickets` - Tickets compartilhados
- `shared_comments` - Comentários compartilhados

### Campos Customizados
- `organization_field_XXXXX` - Substitua XXXXX pelo ID do campo

## 🐛 Troubleshooting

### Problemas Comuns

1. **Erro de política de execução (Windows)**
   ```bash
   Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
   ```

2. **ZCLI não encontrado**
   ```bash
   npm install -g @zendesk/zcli
   ```

3. **Erro de validação**
   ```bash
   zcli apps:validate --debug
   ```

4. **Problemas de deploy**
   ```bash
   zcli apps:deploy --debug
   ```

### Logs de Debug

Para logs mais detalhados:
```bash
zcli apps:server --debug --verbose
```

## 📚 Recursos Adicionais

- [Documentação ZCLI](https://developer.zendesk.com/documentation/apps/app-developer-guide/zcli/)
- [Zendesk Apps Framework](https://developer.zendesk.com/documentation/apps/app-developer-guide/zaf/)
- [API REST Zendesk](https://developer.zendesk.com/api-reference/)

## 🤝 Contribuição

1. Fork o projeto
2. Crie uma branch para sua feature (`git checkout -b feature/AmazingFeature`)
3. Commit suas mudanças (`git commit -m 'Add some AmazingFeature'`)
4. Push para a branch (`git push origin feature/AmazingFeature`)
5. Abra um Pull Request

## 📄 Licença

Este projeto está licenciado sob a Licença MIT - veja o arquivo [LICENSE](LICENSE) para detalhes.

## 📞 Suporte

Para dúvidas ou problemas:
- Verifique os logs no console
- Consulte a documentação do ZCLI
- Abra uma issue no repositório

---

**Desenvolvido para Fundacred** - Aplicativo Zendesk com ZCLI para visualização dinâmica de campos de organização.
