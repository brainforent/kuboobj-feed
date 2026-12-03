# kuboobj-feed

Cópia automática do feed das luminárias KUBOOBJ para o catálogo **"KUBOOBJ - Luminárias"** da Meta (Instagram @kuboobj).

## Por que existe

A hospedagem do site (Locaweb, servidor compartilhado) bloqueia o robô da Meta e não abre exceção. O site gera o feed normalmente, e este repositório guarda uma cópia num endereço que a Meta consegue ler.

## Como funciona

1. O site kubolab.com.br gera o arquivo das luminárias (snippet "KUBOOBJ - feed das luminárias para o catálogo Meta", no Code Snippets):
   `https://kubolab.com.br/wp-content/uploads/kuboobj/feed-meta.csv`
   Ele é regravado de hora em hora e 1 minuto depois que qualquer luminária é salva.
2. A tarefa `.github/workflows/atualizar-feed.yml` copia esse arquivo para cá de hora em hora (aos 37 minutos). Ela só grava se o arquivo vier inteiro.
3. A Meta lê a cópia, também de hora em hora:
   `https://raw.githubusercontent.com/brainforent/kuboobj-feed/main/feed-meta.csv`

Preço, estoque, fotos e peças novas da categoria **Luminárias** do site chegam à Meta sozinhos, em até umas 2 horas.

## Não editar à mão

O `feed-meta.csv` é sobrescrito a cada hora. Mudanças de produto se fazem no site (WooCommerce).

Para forçar uma cópia na hora: aba **Actions** → "Atualizar feed das luminárias" → **Run workflow**.

Criado em 03/12/2026.
