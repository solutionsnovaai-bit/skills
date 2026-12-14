# CTA: chamada final com contadores

## Direção
- Frase grande em caixa alta com uma palavra na cor de acento ("conserto RÁPIDO, garantia DE VERDADE").
- Acima, 3 contadores reais (anos de loja, aparelhos consertados, nota do Google) que giram até o número.
- Um botão em pílula grande para o WhatsApp.

## Receita de código
- Contador: `gsap.to(obj, { v: alvo, duration: 1.6, ease: 'power2.out', scrollTrigger: { trigger, start: 'top 80%', once: true }, onUpdate: () => el.textContent = Math.round(obj.v).toLocaleString('pt-BR') })`.
- Só números que o cliente confirmou. Sem número, sem contador.
