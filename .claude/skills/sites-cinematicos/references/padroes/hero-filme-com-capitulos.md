# Hero: filme contínuo com capítulos

**Referência:** Vellaro (vitrine de sites do Higgsfield). O mais forte que estudamos.

## Direção visual
- Um único take de câmera percorre o processo do negócio, sem corte, em câmera lenta.
- 3 a 6 capítulos, cada um num momento do filme. O fim do vídeo é o "momento bonito".
- Luz natural, cor travada do começo ao fim, herói sempre no centro.

## Direção de design
- Título grande (2 linhas no máximo) + parágrafo de até 30 palavras + 2 tags pequenas por capítulo.
- O texto alterna esquerda e direita, sempre sobre a parte mais escura do quadro.
- O menu do topo vira índice dos capítulos e marca o atual.
- Um degradê escuro de 30 a 40% atrás do texto garante leitura.

## Vídeo
- 10 a 15 s, 16:9, 1080p, sem áudio. Prompt: "one continuous slow camera move through <processo>, no cuts, locked exposure, no text".
- Para trocar de ambiente, encadeie trechos: o último quadro real de um vira o primeiro do próximo.

## Receita de código
Componente base usado por todos os heroes com vídeo:

```tsx
'use client'
import { useEffect, useRef } from 'react'
import gsap from 'gsap'
import { ScrollTrigger } from 'gsap/ScrollTrigger'
gsap.registerPlugin(ScrollTrigger)

type Props = { base: string; count: number; mobileCount: number; heightVh?: number; children?: React.ReactNode }

export function ScrollFilm({ base, count, mobileCount, heightVh = 350, children }: Props) {
  const wrap = useRef<HTMLDivElement>(null)
  const canvas = useRef<HTMLCanvasElement>(null)

  useEffect(() => {
    const isMobile = matchMedia('(max-width: 768px)').matches
    const total = isMobile ? mobileCount : count
    const dir = `${base}/${isMobile ? 'mobile' : 'desktop'}`
    const src = (i: number) => `${dir}/frame_${String(i + 1).padStart(4, '0')}.webp`
    const imgs: HTMLImageElement[] = []
    const load = (i: number) => { if (imgs[i]) return; const im = new Image(); im.src = src(i); imgs[i] = im }
    for (let i = 0; i < total; i += 4) load(i)            // primeiro um a cada 4
    requestIdleCallback?.(() => { for (let i = 0; i < total; i++) load(i) })

    const ctx = canvas.current!.getContext('2d')!
    const draw = (i: number) => {
      let k = i; while (k > 0 && !(imgs[k]?.complete)) k--  // usa o frame pronto mais próximo
      const im = imgs[k]; if (!im?.complete) return
      const c = canvas.current!; const dpr = Math.min(devicePixelRatio, 2)
      c.width = c.clientWidth * dpr; c.height = c.clientHeight * dpr
      const s = Math.max(c.width / im.width, c.height / im.height)   // cover
      ctx.drawImage(im, (c.width - im.width * s) / 2, (c.height - im.height * s) / 2, im.width * s, im.height * s)
    }
    const state = { f: 0 }
    const tween = gsap.to(state, {
      f: total - 1, ease: 'none',
      scrollTrigger: { trigger: wrap.current, start: 'top top', end: `+=${heightVh}%`, scrub: 0.6, pin: true },
      onUpdate: () => draw(Math.round(state.f)),
    })
    imgs[0].onload = () => draw(0)
    return () => { tween.scrollTrigger?.kill(); tween.kill() }
  }, [base, count, mobileCount, heightVh])

  return (
    <section ref={wrap} className="relative h-svh w-full overflow-hidden bg-black">
      <img src={`${base}/desktop/frame_0001.webp`} alt="" className="absolute inset-0 h-full w-full object-cover" fetchPriority="high" />
      <canvas ref={canvas} className="absolute inset-0 h-full w-full" />
      <div className="relative z-10 h-full">{children}</div>
    </section>
  )
}
```

Capítulos: uma `gsap.timeline` no mesmo ScrollTrigger, com um `label` por capítulo; cada bloco de texto entra com `opacity` e `y` e sai antes do próximo. Respeitar `prefers-reduced-motion`: mostrar o último frame e os capítulos em lista.
