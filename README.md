<p align="center"><img src="docs/brand/rescoldo-fenix.svg" alt="" width="96"></p>

# Rescoldo

Rescoldo es un agente de ventas que corre en tu compu. Busca empresas que encajan con tu cliente ideal, encuentra a la persona que decide, comprueba que su email existe y escribe desde tu propio correo. También contesta las respuestas y pone la reunión en tu calendario. Vos aprobás todo lo que sale.

Funciona con tu suscripción de Claude o de Codex, desde tu propia cuenta. Tus datos quedan en tu máquina, en una base SQLite que podés abrir cuando quieras.

## El equipo

Rescoldo trabaja con cinco seres, uno por oficio. En el panel, cada acción del historial lleva la silueta del ser que la hizo.

| | Ser | Oficio |
|---|---|---|
| <img src="sellbird/web/ser-yesca.svg" width="36" alt=""> | **Yesca** | Busca empresas, encuentra a quien decide y verifica su email |
| <img src="sellbird/web/ser-carbonilla.svg" width="36" alt=""> | **Carbonilla** | Escribe cada email, con el motivo para escribirle hoy |
| <img src="sellbird/web/ser-pavesa.svg" width="36" alt=""> | **Pavesa** | Envía lo que aprobaste, dentro de tus horarios y límites |
| <img src="sellbird/web/ser-fuelle.svg" width="36" alt=""> | **Fuelle** | Lee las respuestas, contesta y agenda la reunión |
| <img src="sellbird/web/ser-temple.svg" width="36" alt=""> | **Temple** | Mide qué funciona y arma los números de la semana |

## Instalación

Necesitás Python 3.11 o más nuevo.

```bash
pip install git+https://github.com/gonsett/rescoldo
```

Mejor si lo instalás en un entorno propio:

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate    macOS y Linux: source .venv/bin/activate
pip install git+https://github.com/gonsett/rescoldo
```

Después:

```bash
rescoldo setup        # te pregunta lo necesario, una cosa por vez
rescoldo dashboard    # abre el panel en tu compu
rescoldo run          # arranca el agente
```

Si Windows bloquea `rescoldo.exe` (pasa con el Control de aplicaciones inteligente, que frena programas nuevos sin firma), usá `python -m sellbird` en su lugar: es el mismo comando, por ejemplo `python -m sellbird dashboard`.

El panel abre en `http://127.0.0.1:5555` con un enlace privado que imprime el propio comando. No compartas ese enlace: es la llave del panel.

## Lo que necesita

- **Un correo para enviar.** Gmail o Google Workspace (recomendado, en un dominio secundario), Microsoft 365 o cualquier SMTP.
- **Un verificador de emails.** Reoon, ZeroBounce o Hunter tienen planes gratis. Sin verificador, Rescoldo no envía a direcciones adivinadas.
- **Tu IA.** Claude Code con tu cuenta, o Codex en macOS y Linux.

Las claves van en un archivo `.env` en tu compu y nunca se suben a ningún lado. `.env.example` lista todas.

## Cómo te cuida

- Todo email espera tu aprobación, salvo que actives el piloto automático a propósito.
- Tiene límite diario de envíos, horario de silencio y lista de personas a las que nunca escribir.
- Corta las secuencias apenas alguien de la empresa contesta.
- Si rebotan demasiados emails, frena solo.

## Comandos útiles

```bash
rescoldo status       # cómo viene todo
rescoldo outbox       # lo que espera tu aprobación
rescoldo discover     # buscar empresas (siempre estima el costo primero)
rescoldo export       # la lista de contactos en CSV
rescoldo sending pause  # frena todos los envíos
```

El comando `sellbird` sigue andando y hace lo mismo.

## Origen y licencia

Rescoldo es una versión de [Sellbird](https://github.com/ethanplusai/sellbird), un proyecto de código abierto de Voyage Studios LLC y sus colaboradores, que antes se llamaba Harvey. Esta versión cambia el nombre, la identidad visual y los textos al español. El motor es el de Sellbird.

Se distribuye bajo la licencia **GNU AGPL-3.0**, igual que el original. El texto completo está en [LICENSE](LICENSE) y los avisos de autoría en [NOTICE](NOTICE). La documentación original de Sellbird, en inglés, está en [README-sellbird.md](README-sellbird.md).
