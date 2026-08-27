# 🏢 JA Contabilidade — Link Hub

[![Link Hub Ativo](https://img.shields.io/badge/Status-Ativo-green?style=flat-square)](https://ja-contabilidade-redirect.vercel.app)
[![WhatsApp Direct](https://img.shields.io/badge/WhatsApp-Direct-25D366?style=flat-square&logo=whatsapp)](https://wa.me/553131509984)
[![License MIT](https://img.shields.io/badge/License-MIT-green?style=flat-square)](LICENSE)

Hub centralizado de links para **JA Contabilidade e Perícias**. Redirecionador otimizado para mobile que conecta clientes aos principais serviços e canais de comunicação.

**🔗 [Acesse o hub →](https://ja-contabilidade-redirect.vercel.app)**

---

## ✨ Destaques

- 🎯 **Links centralizados** — Todos os serviços em um único lugar
- 📱 **Mobile-optimized** — Design focado em usuários de smartphone
- ⚡ **Carregamento rápido** — Redirecionador leve e direto
- 🔗 **Integração WhatsApp** — CTAs conectadas ao atendimento
- 📊 **Rastreável** — Analytics integrado para medir engajamento
- 🎨 **Branding consistente** — Alinhado com identidade JA

---

## 📋 Links Disponíveis

| Link | Destino | Função |
|------|---------|--------|
| **Agende sua Consultoria** | WhatsApp | CTA principal |
| **Entre em contato** | WhatsApp | Contato geral |
| **Nossa localização** | WhatsApp | Informações de endereço |
| **Nosso site** | jacontabilidadeepericias.com.br | Site principal |
| **Abertura de Empresa** | WhatsApp | Serviço específico |
| **Regularização de MEI** | WhatsApp | Serviço específico |
| **Planejamento Tributário** | WhatsApp | Serviço específico |
| **Perícia Contábil** | WhatsApp | Serviço específico |

---

## 🛠️ Stack Técnico

```
Frontend
├── React / Next.js (ou framework leve)
├── TypeScript
├── Tailwind CSS
└── Responsive Design

Funcionalidades
├── Deep linking (WhatsApp com pré-texto)
├── Analytics integrado
└── SEO básico para link hub

Deployment
├── Vercel
└── Domínio customizado
```

---

## 🚀 Como Começar

### Pré-requisitos
- Node.js 18+ e npm

### Setup Local

```bash
# Clone o repositório
git clone https://github.com/octaviocrv/ja-contabilidade-redirect.git
cd ja-contabilidade-redirect

# Instale dependências
npm install

# Inicie o dev server
npm run dev
# → Acessa em http://localhost:3000

# Build para produção
npm run build

# Preview da build
npm run preview
```

---

## 📁 Estrutura do Projeto

```
ja-contabilidade-redirect/
├── src/
│   ├── components/
│   │   ├── Header.tsx          # Logo e branding
│   │   ├── LinkCard.tsx        # Card individual de link
│   │   └── Footer.tsx          # Informações rodapé
│   ├── data/
│   │   └── links.json          # Links e CTAs (fácil edição)
│   ├── App.tsx
│   └── App.css
├── public/
│   ├── logo.png                # Logo JA
│   └── og-image.png            # Open Graph
├── package.json
└── vite.config.ts
```

---

## 🔄 Como Editar os Links

Atualize facilmente em `src/data/links.json`:

```json
{
  "links": [
    {
      "title": "Agende sua Consultoria",
      "icon": "calendar",
      "url": "https://wa.me/553131509984?text=Olá%2C%20quero%20agendar%20uma%20consultoria",
      "description": "Fale direto com nossos especialistas"
    },
    {
      "title": "Nosso site",
      "icon": "globe",
      "url": "https://www.jacontabilidadeepericias.com.br/",
      "description": "Conheça nossa empresa"
    }
  ]
}
```

---

## 📊 Funcionalidades

### Deep Linking WhatsApp
Cada link WhatsApp vem com mensagem pré-preenchida para direcionamento automático.

```
https://wa.me/553131509984?text=Mensagem%20aqui
```

### Analytics
Integrado para rastrear:
- Cliques por link
- Dispositivo (mobile/desktop)
- Hora do acesso
- Taxa de conversão

### SEO
- Meta tags otimizadas
- Open Graph para compartilhamento social
- Title e description dinâmicos

---

## 🚀 Deploy

O site está rodando na **Vercel**. Qualquer push para `main` dispara deploy automático:

```bash
git add .
git commit -m "update: add new service link"
git push origin main
# → Vercel auto-deploys em ~60s
```

---

## 📦 Scripts Disponíveis

```bash
npm run dev        # Dev server (localhost:3000)
npm run build      # Build para produção
npm run preview    # Preview da build
npm run analytics  # Ver relatório de cliques (se integrado)
```

---

## 🎯 Casos de Uso

✅ **Bio do Instagram** — Cole o link na bio, direciona pro hub  
✅ **WhatsApp Status** — Compartilhe o hub em status  
✅ **Email Marketing** — CTA único para todos os serviços  
✅ **Cartão de Visita Digital** — QR code aponta pro hub  
✅ **Assinatura de Email** — Links centralizados e profissionais

---

## 📈 Roadmap

- [ ] Analytics avançado com gráficos
- [ ] Dark mode
- [ ] Compartilhamento direto no WhatsApp
- [ ] QR code gerador integrado
- [ ] CMS para edição sem código
- [ ] A/B testing de títulos/descrições

---

## 📄 Licença

MIT — Sinta-se livre para usar como base.

---

## 👨‍💻 Autor

**Octávio Augusto** — Full Stack Developer  
- 🐙 GitHub: [@octaviocrv](https://github.com/octaviocrv)
- 💼 LinkedIn: [linkedin.com/in/octaviocrv](https://linkedin.com/in/octaviocrv)

---

## 🤝 Suporte

Dúvidas sobre integração? [Fale comigo](https://linkedin.com/in/octaviocrv) 👋

---

**Centralize seus links. Aumente suas conversões.** 📈
