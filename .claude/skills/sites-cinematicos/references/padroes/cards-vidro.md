# Cards: cartões de vidro

## Direção
- 2 ou 3 cartões sobre a imagem, cada um com **uma** informação real: nota do Google com estrelas, "aberto até 19h hoje", botão de WhatsApp.

## Receita de código
```tsx
export function GlassCard({ children }: { children: React.ReactNode }) {
  return (
    <div className="rounded-2xl border border-white/20 bg-white/10 p-4 shadow-[0_8px_32px_rgba(0,0,0,.25)] backdrop-blur-xl">
      {children}
    </div>
  )
}
```
- Entram com mola, um depois do outro (`stagger: 0.12`, `ease: 'back.out(1.4)'`).
- "Aberto até…" calculado no cliente a partir dos horários em `lib/site.ts`, no fuso de São Paulo.
