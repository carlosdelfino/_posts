---
title: "CryptoLab: um laboratório de criptografia interativo — da Cifra de César ao Ethereum"
tags: [criptografia, cryptolab, blockchain, bitcoin, ethereum, aes, des, rsa, elgamal, hash, educacao, open-source]
categories: [projetos]
layout: article
share: true
toc: true
comments: true
coinbase:
  show: false
google:
  plusone: true
ads:
  show: true
tagcloud: true
---

Publiquei um novo projeto no ar: o **CryptoLab — Laboratório de Criptografia**, uma página interativa onde você executa, ao vivo no navegador, os principais algoritmos da história da criptografia — da Cifra de César aos endereços de Bitcoin e Ethereum. Sem instalação, sem cadastro: cada aba é uma ferramenta pronta para experimentar.

**Experimente agora:** [carlosdelfino.eti.br/cryptolab/](https://carlosdelfino.eti.br/cryptolab/)

<!--more-->

## O que é o CryptoLab

Uma SPA (Single Page Application) em **React + Vite**, publicada via GitHub Pages, em que todos os algoritmos foram implementados em **JavaScript puro** — propositalmente sem bibliotecas criptográficas. A intenção é didática: expor os passos internos que as bibliotecas de produção escondem, para quem quer *entender* e não apenas *usar*.

Cada aba da página traz três camadas:

1. **Ferramenta interativa** — no estilo de referências como [DCode](https://www.dcode.fr/) e o *md5hashgenerator* (Dan's Tools): digite o texto, ajuste os parâmetros e veja o resultado com botão de copiar;
2. **Diagrama de blocos** — os estágios do processo criptográfico desenhados em caixas e setas (ex.: DES mostra IP → 16 rodadas de Feistel → troca final → IP⁻¹, com os valores reais do seu input em cada bloco);
3. **Card de história** — quem criou, em que ano, quais empresas/instituições estavam envolvidas, por que o método foi desenvolvido, em que pesquisa se baseia e onde é mais usado hoje.

## O que você encontra em cada aba

| Aba | Conteúdo |
| --- | --- |
| **César** | cifra/decifra com o deslocamento clássico — e uma tabela de força bruta que prova por que ela caiu |
| **Vigenère** | a "cifra indescifrável" com palavra-chave e trace letra a letra |
| **Outras Clássicas** | Atbash (bíblica), ROT13 (Usenet), Transposição/Rail Fence e Playfair com a grade 5×5 |
| **DES** | cifra de bloco da IBM/NSA: as 16 rodadas de Feistel, subchaves e S-boxes visíveis passo a passo, mais modo ECB sobre texto |
| **AES** | AES-128 com a matriz de estado 4×4 após SubBytes, ShiftRows, MixColumns e AddRoundKey de cada rodada |
| **Hashes** | um único texto gera MD5, SHA-1, SHA-256, SHA3-256, Keccak-256 e RIPEMD-160 lado a lado + demo do efeito avalanche |
| **RSA & DH** | geração de chaves RSA com primos reais e o acordo Diffie–Hellman entre Alice e Bob, número a número |
| **ElGamal** | a cifragem probabilística (c₁, c₂) que recicla o DH — ancestral do DSA/ECDSA |
| **Blockchain** | de uma chave privada secp256k1 ao endereço Bitcoin (Base58Check) e Ethereum (EIP-55) reais, mais assinar e verificar ECDSA |
| **Linha do Tempo** | de ~1900 a.C. aos algoritmos pós-quânticos publicados pelo NIST em 2024 |

## Verificação e confiança

As implementações não pedem fé: o repositório traz `scripts/test-crypto.mjs` com **30 vetores de teste oficiais** — DES (FIPS), AES-128 (FIPS-197), MD5/SHA/Keccak/RIPEMD-160, RSA (o clássico p=61, q=53, e=17), Diffie–Hellman, ElGamal e os endereços reais gerados pela chave privada `d=1` (`1BgGZ9tcN4rm9KBzDn7KprQz87SZ26SAMH` no Bitcoin, `0x7E5F4552091A69125d5DfCb7b8C2659029395Bdf` no Ethereum). Os testes rodam no GitHub Actions antes de cada deploy — se quebrar, não publica.

> ⚠️ Como toda implementação didática, **não use em produção** — para sistemas reais, prefira bibliotecas auditadas (WebCrypto, libsodium, OpenSSL).

## Convite: experimente e colabore

O projeto é aberto e **sugestões são muito bem-vindas**:

- 🧪 **Experimente** as ferramentas em [carlosdelfino.eti.br/cryptolab/](https://carlosdelfino.eti.br/cryptolab/) — teste seus próprios textos, chaves e mensagens;
- 💡 **Sugira novos algoritmos e melhorias** abrindo uma issue em [github.com/carlosdelfino/cryptolab/issues](https://github.com/carlosdelfino/cryptolab/issues) — candidatos naturais: Enigma, RC4, Blowfish, ChaCha20, Ed25519, Bcrypt/Argon2, criptografia homomórfica, ZK-proofs;
- 🐛 **Reporte bugs** ou imprecisões históricas/matemáticas;
- 🔀 **Contribua com código**: o processo é o de sempre — issue descrevendo a proposta, branch, commits e PR vinculando a issue.

O código está em [github.com/carlosdelfino/cryptolab](https://github.com/carlosdelfino/cryptolab), sob licença aberta. Bom laboratório — e que a força da confusão e da difusão esteja com você!
