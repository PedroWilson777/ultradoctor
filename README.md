# Clínica UltraDoctor — Site Institucional

Site institucional single-file da **Clínica UltraDoctor** (Teixeira de Freitas/BA), pronto pra hospedar no GitHub Pages e indexar no Google.

## 📁 Estrutura

```
ultradoctor-site/
├── index.html       # Site completo (HTML + CSS + JS embarcados)
├── robots.txt       # Regras pra crawlers (Google, Bing, etc.)
├── sitemap.xml      # Mapa do site pro Google indexar
├── .nojekyll        # Diz ao GitHub Pages pra não processar com Jekyll
└── README.md        # Este arquivo
```

## 🚀 Como hospedar no GitHub Pages

### 1. Criar repositório
- Vá em github.com → **New repository**
- Nome sugerido: `ultradoctor` ou `clinica-ultradoctor`
- Marca como **Public**
- Não inicialize com README (já temos um)

### 2. Subir os arquivos
No terminal, dentro da pasta `ultradoctor-site`:

```bash
git init
git add .
git commit -m "Site institucional UltraDoctor"
git branch -M main
git remote add origin https://github.com/SEU-USUARIO/ultradoctor.git
git push -u origin main
```

### 3. Ativar GitHub Pages
- No repo → **Settings** → **Pages**
- Em "Source": selecione **Deploy from a branch**
- Branch: `main` → Folder: `/ (root)` → **Save**
- Aguarde 1–2 minutos. O site sairá em:
  `https://SEU-USUARIO.github.io/ultradoctor/`

### 4. (Opcional) Domínio próprio — recomendado
Pra ranquear bem no Google, vale ter domínio próprio (ex: `ultradoctor.com.br`):

1. Comprar o domínio em Registro.br (~R$40/ano)
2. No GitHub → **Settings** → **Pages** → **Custom domain** → digitar `ultradoctor.com.br`
3. No painel do Registro.br, criar registros DNS apontando pro GitHub:
   - **A** → `185.199.108.153`
   - **A** → `185.199.109.153`
   - **A** → `185.199.110.153`
   - **A** → `185.199.111.153`
   - **CNAME** `www` → `SEU-USUARIO.github.io`
4. No GitHub, marcar **Enforce HTTPS** (depois que validar o certificado, ~24h)

## 🔍 Indexação no Google

Depois de no ar:

1. **Google Search Console** → https://search.google.com/search-console
2. Adicionar a propriedade (URL completa do site)
3. Validar (via meta tag ou DNS)
4. Em "Sitemaps", enviar: `https://SEU-DOMINIO/sitemap.xml`
5. Em 7–14 dias o Google começa a mostrar o site nas buscas

**Google Meu Negócio** (CRÍTICO pra clínica):
- Cadastrar a clínica em https://www.google.com/business
- Linkar o site
- Aparecer no Maps + buscas locais ("clínica em Teixeira de Freitas")

## ✏️ O que ainda falta preencher

Procure no `index.html` por estes pontos pra atualizar:

- **`og:image` e `og:url`**: trocar pelo domínio final
- **Coordenadas geo (latitude/longitude)**: confirmar no JSON-LD (linha ~74)
- **Responsável Técnico** e **Diretor Médico** no rodapé (exigência do CFM pra publicidade médica)
- Considerar adicionar fotos reais da clínica
- Política de Privacidade e Termos de Uso (LGPD)

## 👨‍⚕️ Equipe médica — como editar

A lista de médicos por especialidade está num único objeto JS dentro do `index.html`. Procure pelo comentário:

```
// EQUIPE MÉDICA — DADOS FICTÍCIOS (substituir quando receber dados reais)
```

Cada especialidade tem o formato:

```javascript
urologia: {
  title: '<em>Urologia</em>',
  sub: 'Texto curto que aparece abaixo do título no modal.',
  list: [
    {
      name: 'Dr. Nome Sobrenome',
      title: 'Especialidade · Subespecialidade',
      registry: 'CRM-BA 12345',
      education: 'Universidade Federal da Bahia',
      schedule: 'Segunda, quarta e sexta',
      initials: 'NS',                                       // 2 letras (placeholder)
      gradient: 'linear-gradient(135deg, #0E3B2E, #1F5A45)' // placeholder
    }
  ]
}
```

### Para adicionar foto real:
Substitua `initials` e `gradient` por `photo`:

```javascript
{
  name: 'Dr. Nome Sobrenome',
  title: 'Urologista',
  registry: 'CRM-BA 12345',
  education: '...',
  schedule: '...',
  photo: 'fotos/dr-nome.jpg'   // basta isto: o avatar usa imagem automaticamente
}
```

Crie uma pasta `fotos/` no repo e suba as imagens (recomendo quadradas, 400x400px, JPG/WebP).

### Os números de registro (CRM, CREFITO, CRP, CRFa) e nomes estão **todos como `00000` e fictícios** — substituir antes de publicar de verdade pra evitar problema com os conselhos profissionais.

## 🎨 Customizações rápidas

Todas as cores estão em variáveis CSS (`:root`), então é fácil ajustar:

```css
--green-deep: #0E3B2E;   /* Verde principal */
--clay: #B85C38;         /* Acento terracota */
--gold: #C9A961;         /* Detalhe dourado */
```

Pra trocar logo, ajuste o `.logo-mark` e `.logo` no HTML/CSS.

## 📞 Telefones configurados

- WhatsApp principal: **(73) 99984-0511**
- WhatsApp secundário: **(73) 98880-7628**
- Fixo: **(73) 3011-2200**

Se quiser trocar o número do botão do WhatsApp, busque por `5573999840511` no `index.html` e substitua.

---

Construído com ❤️ pra Lord Pedro.
