/* Cosmos - OnePage React (Tailwind)

Instruções rápidas (leia antes de editar):

Este é um componente React pronto para deploy em Vercel/Netlify.

Requisitos: Node 18+, npm ou yarn, TailwindCSS instalado. Para facilidade, o projeto foi escrito como um componente único que pode ser usado em Create React App / Vite.

Personalize: substitua /public/logo.png pela sua logo, atualize colorsTailwind no arquivo tailwind.config.js se desejar tons nude.

Produtos: coloque seus produtos em src/data/products.js (modelo incluído). Se preferir, conecte a uma API ou CMS.


O arquivo abaixo é um exemplo de página completa (hero, vitrine, modal de produto, carrinho básico simulado, integração WhatsApp e instruções de deploy no final). */

import React, { useState } from 'react';

// Exemplo de dados — substitua por sua lista real (ou importe CSV/JSON) const PRODUCTS = [ { id: 1, title: 'Perfume Desire 50ml', price: 129.9, img: '/placeholder-product-1.jpg', category: 'Perfumaria' }, { id: 2, title: 'Óleo Sensual 100ml', price: 49.9, img: '/placeholder-product-2.jpg', category: 'Sexshop' }, { id: 3, title: 'Batom Matte Nude', price: 29.9, img: '/placeholder-product-3.jpg', category: 'Cosméticos' } ];

export default function CosmosSite() { const [products] = useState(PRODUCTS); const [query, setQuery] = useState(''); const [selected, setSelected] = useState(null); const [cart, setCart] = useState([]);

function addToCart(p) { setCart(prev => [...prev, p]); alert(${p.title} adicionado ao carrinho (simulação)); }

function handleWhatsAppCheckout() { // Cria mensagem com itens do carrinho e abre WhatsApp (web ou app) const items = cart.map(i => - ${i.title} R$ ${i.price.toFixed(2)}).join('\n'); const msg = Olá! Gostaria de comprar:\n${items}\nTotal: R$ ${cart.reduce((s, i) => s + i.price, 0).toFixed(2)}; const encoded = encodeURIComponent(msg); const phone = '55SEUNUMERODOPIX'; // substitua com seu número (ex: 5511999999999) window.open(https://wa.me/${phone}?text=${encoded}, '_blank'); }

const filtered = products.filter(p => ( p.title.toLowerCase().includes(query.toLowerCase()) || p.category.toLowerCase().includes(query.toLowerCase()) ));

return ( <div className="min-h-screen bg-[#FFF9F6] text-[#3C2A21] font-sans"> {/* Header */} <header className="max-w-6xl mx-auto px-6 py-8 flex items-center justify-between"> <div className="flex items-center gap-4"> <img src="/logo.png" alt="Cosmos" className="w-28 h-auto object-contain" /> <div> <h1 className="text-2xl font-serif tracking-wide">COSMOS</h1> <p className="text-sm">Onde o desejo floresce</p> </div> </div> <nav className="hidden md:flex gap-6 items-center"> <a href="#produtos" className="hover:underline">Produtos</a> <a href="#sobre" className="hover:underline">Sobre</a> <a href="#contato" className="hover:underline">Contato</a> <button onClick={() => window.scrollTo({ top: document.body.scrollHeight, behavior: 'smooth'})} className="bg-[#EEDDD4] px-4 py-2 rounded-md">Carrinho ({cart.length})</button> </nav> <div className="md:hidden"> <button onClick={() => document.getElementById('produtos')?.scrollIntoView({behavior:'smooth'})}>Menu</button> </div> </header>

{/* Hero */}
  <section className="max-w-6xl mx-auto px-6 py-12 flex flex-col md:flex-row items-center gap-8">
    <div className="flex-1">
      <h2 className="text-4xl md:text-5xl font-serif mb-4">Beleza, desejo e cuidado.</h2>
      <p className="mb-6 max-w-xl">Produtos selecionados em tons nude, pensados para quem quer se sentir confiante e poderosa. Cosméticos, perfumaria e uma linha sensual discreta — tudo em um só lugar.</p>
      <div className="flex gap-4">
        <a href="#produtos" className="px-6 py-3 rounded-full border border-transparent shadow-sm">Ver produtos</a>
        <a href="#contato" className="px-6 py-3 rounded-full">Fale conosco</a>
      </div>
    </div>
    <div className="flex-1">
      <div className="rounded-2xl overflow-hidden shadow-xl bg-white p-6">
        <img src="/hero-product.jpg" alt="Cosmos destaque" className="w-full h-72 object-cover rounded-lg" />
      </div>
    </div>
  </section>

  {/* Produtos */}
  <section id="produtos" className="max-w-6xl mx-auto px-6 py-8">
    <div className="flex items-center justify-between mb-6">
      <h3 className="text-2xl font-serif">Nossos produtos</h3>
      <div className="flex gap-2 items-center">
        <input value={query} onChange={e => setQuery(e.target.value)} placeholder="Buscar..." className="px-3 py-2 rounded-md border" />
        <button onClick={() => window.scrollTo({ top: document.getElementById('contato').offsetTop, behavior: 'smooth'})} className="px-3 py-2">Contato</button>
      </div>
    </div>
    <div className="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 gap-6">
      {filtered.map(p => (
        <article key={p.id} className="bg-white rounded-xl p-4 shadow hover:shadow-lg transition">
          <img src={p.img} alt={p.title} className="w-full h-48 object-cover rounded-md mb-4" />
          <h4 className="font-semibold">{p.title}</h4>
          <p className="text-sm text-gray-600 mb-2">R$ {p.price.toFixed(2)}</p>
          <div className="flex gap-2">
            <button onClick={() => setSelected(p)} className="px-3 py-2 border rounded">Ver</button>
            <button onClick={() => addToCart(p)} className="px-3 py-2 bg-[#EEDDD4] rounded">Comprar</button>
          </div>
        </article>
      ))}
    </div>
  </section>

  {/* Modal de produto */}
  {selected && (
    <div className="fixed inset-0 bg-black/40 flex items-center justify-center p-6">
      <div className="bg-white rounded-xl max-w-2xl w-full p-6">
        <div className="flex gap-6">
          <img src={selected.img} className="w-48 h-48 object-cover rounded" />
          <div className="flex-1">
            <h3 className="text-2xl">{selected.title}</h3>
            <p className="mt-2">R$ {selected.price.toFixed(2)}</p>
            <p className="mt-4 text-sm">Descrição curta do produto. Substitua por texto real.</p>
            <div className="mt-6 flex gap-3">
              <button onClick={() => addToCart(selected)} className="px-4 py-2 bg-[#EEDDD4] rounded">Adicionar ao carrinho</button>
              <button onClick={() => { setSelected(null); }} className="px-4 py-2 border rounded">Fechar</button>
            </div>
          </div>
        </div>
      </div>
    </div>
  )}

  {/* CTA WhatsApp fixo */}
  <div className="fixed right-6 bottom-6">
    <div className="flex flex-col items-end gap-3">
      <button onClick={handleWhatsAppCheckout} className="bg-[#25D366] p-3 rounded-full shadow-lg">WhatsApp</button>
      <a href="https://wa.me/55SEUNUMERODOPIX?text=Ol%C3%A1" target="_blank" rel="noreferrer" className="bg-[#EEDDD4] p-3 rounded-full shadow">Mensagem</a>
    </div>
  </div>

  {/* Sobre e Contato */}
  <footer id="contato" className="max-w-6xl mx-auto px-6 py-12 mt-12 border-t">
    <div className="grid grid-cols-1 md:grid-cols-2 gap-8">
      <div>
        <h4 className="text-xl font-serif">Sobre a Cosmos</h4>
        <p className="mt-3">Cosmos é uma revendedora de cosméticos e produtos sensuais pensada para quem busca discrição, qualidade e bom gosto.</p>
        <p className="mt-3">Endereço (opcional) • Horário • Telefone</p>
      </div>
      <div>
        <h4 className="text-xl font-serif">Fale conosco</h4>
        <form onSubmit={(e) => { e.preventDefault(); alert('Mensagem enviada (simulação)'); }} className="mt-3 flex flex-col gap-3">
          <input placeholder="Nome" className="px-3 py-2 border rounded" />
          <input placeholder="Email ou telefone" className="px-3 py-2 border rounded" />
          <textarea placeholder="Mensagem" className="px-3 py-2 border rounded" />
          <div className="flex gap-2">
            <button type="submit" className="px-4 py-2 bg-[#EEDDD4] rounded">Enviar</button>
            <button type="button" onClick={() => window.open('https://cosmospf.lojavirtualnuvem.com.br', '_blank')} className="px-4 py-2 border rounded">Ver loja atual</button>
          </div>
        </form>
      </div>
    </div>

    <div className="mt-8 text-center text-sm text-gray-500">© {new Date().getFullYear()} Cosmos — Revendedora O Boticário. Pagamentos via Pix / Cartão (configurar gateway).</div>
  </footer>

  {/* Instruções de deploy (visíveis no código) */}
  {/*
    Deploy rápido:
    1) Criar repositório no GitHub e subir este projeto (ou use "Create React App" / Vite boilerplate e cole este componente em src/App.jsx).
    2) Build: npm run build (gera pasta /dist ou /build).
    3) Vercel: conectar repositório -> Deploy automático.
       Netlify: arrastar pasta build (ou conectar repositório e configurar build command "npm run build").
    4) Domínio personalizado: no painel Vercel/Netlify configure domínio e atualize DNS (apontar A/CNAME conforme instruções da plataforma).

    Observações sobre integrar com sua loja atual (lojavirtualnuvem):
    - Se você quer manter a lojavirtualnuvem como plataforma de pagamentos e gestão de pedidos, provavelmente não conseguirá substituir o layout diretamente sem usar o editor/tema da plataforma.
    - Alternativa: usar este site como vitrine e linkar os produtos ao carrinho da sua loja atual (cada produto pode apontar para a URL de compra do produto na lojavirtualnuvem).

    Se quiser, eu:
    - adapto o projeto para importar os produtos diretamente do seu site (posso extrair via export CSV ou via scraping das páginas de produto);
    - crio uma versão pronta para Vercel e te envio o passo a passo com imagens.
  */}
</div>

); }

