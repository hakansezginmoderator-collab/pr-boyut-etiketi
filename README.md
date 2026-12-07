# 🏷️ PR Boyut Etiketi

Pull request'leri değişen satır sayısına göre otomatik olarak **size/XS, S, M, L, XL** diye etiketler.
Böylece inceleme yapanlar hangi PR'ın hızlı bakılabileceğini bir bakışta görür.

## Kullanım
`.github/workflows/pr-boyut.yml`:
```yaml
name: PR boyutu
on:
  pull_request:
    types: [opened, synchronize, reopened]
permissions:
  pull-requests: write
  issues: write
jobs:
  etiketle:
    runs-on: ubuntu-latest
    steps:
      - uses: hakansezginmoderator-collab/pr-boyut-etiketi@v1
        with:      # isteğe bağlı sınırlar
          xs: 10
          s: 50
          m: 200
          l: 500
```

| Etiket | Değişen satır (varsayılan) |
|---|---|
| size/XS | ≤ 10 |
| size/S | ≤ 50 |
| size/M | ≤ 200 |
| size/L | ≤ 500 |
| size/XL | > 500 |

Fork'tan gelen PR'larda token salt okunurdur. Bu durumda `pull_request_target` olayını kullanın.

## ❤️ Destek
İşinize yaradıysa [sponsor olabilirsiniz](https://github.com/sponsors/hakansezginmoderator-collab).

## Lisans
MIT
