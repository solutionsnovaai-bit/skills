# CTA: balão de WhatsApp com inércia

## Direção
- Botão redondo no canto inferior direito que entra com um pulo de mola depois do hero, acompanha a rolagem com atraso elástico e volta ao lugar quando ela para.
- Ao tocar, abre um balão com a mensagem pronta e um botão "Chamar no WhatsApp".

## Receita de código
```tsx
'use client'
import { motion, useScroll, useVelocity, useSpring, useTransform } from 'motion/react'
import { useState } from 'react'

export function WhatsAppBubble({ phone, text }: { phone: string; text: string }) {
  const [open, setOpen] = useState(false)
  const { scrollY } = useScroll()
  const vel = useVelocity(scrollY)
  const lag = useSpring(useTransform(vel, [-3000, 0, 3000], [24, 0, -24]), { stiffness: 220, damping: 18 })
  const href = `https://wa.me/${phone}?text=${encodeURIComponent(text)}`
  return (
    <motion.div style={{ y: lag }} initial={{ scale: 0 }} animate={{ scale: 1 }}
      transition={{ type: 'spring', stiffness: 400, damping: 14, delay: 1.2 }}
      className="fixed bottom-[max(1rem,env(safe-area-inset-bottom))] right-4 z-50">
      {open && (
        <motion.div initial={{ opacity: 0, y: 8 }} animate={{ opacity: 1, y: 0 }}
          className="mb-3 w-64 rounded-2xl bg-white p-4 text-sm text-neutral-800 shadow-xl">
          <p>{text}</p>
          <a href={href} className="mt-3 block rounded-full bg-[#25D366] px-4 py-2 text-center font-medium text-white">Chamar no WhatsApp</a>
        </motion.div>
      )}
      <button onClick={() => setOpen(o => !o)} aria-label="Falar no WhatsApp"
        className="ml-auto grid size-14 place-items-center rounded-full bg-[#25D366] shadow-lg active:scale-95">
        {/* ícone do WhatsApp em SVG */}
      </button>
    </motion.div>
  )
}
```
- Nunca cobrir o CTA principal nem o rodapé no mobile; esconder durante o pin do hero se atrapalhar a leitura.
