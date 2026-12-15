# 🍽️ Restaurante ESP32 — Pedidos por mesa direto pra cozinha

Sistema completo de pedidos rodando **100% num ESP32**: sem servidor pago, sem mensalidade e sem aplicativo pra instalar. O ESP32 entra na **rede Wi-Fi normal do restaurante** e todo mundo na mesma rede acessa as telas pelo navegador. Quem faz o pedido é o **garçom**, no celular ou tablet — o cliente não tem acesso ao cardápio (sem QR code na mesa).

## Como funciona

1. O ESP32 se conecta na **rede Wi-Fi que já existe no restaurante** (a mesma que todo mundo usa), igual a um celular. Ele fica acessível em **`http://restaurante.local`** pra qualquer aparelho na rede.
2. **Página inicial — cada um escolhe sua tela:** ao abrir `http://restaurante.local`, aparecem **5 botões bem grandes: 🧑‍🍳 Garçom, 🍳 Cozinha, 🔥 Churrasco, ⚙️ Admin (cardápio e relatório) e 🖨️ Impressora**. Cada pessoa toca **uma vez** na sua estação e salva o endereço daquela tela nos **favoritos ou na tela inicial do aparelho**. Nas próximas vezes, abre direto na tela dela, sem precisar escolher de novo.
3. **Tela do garçom:** cada garçom abre a página inicial e toca em **Garçom** (ou abre direto `http://restaurante.local/garcom`) no celular ou tablet, **escolhe a mesa** numa grade de botões (Mesa 1 a 20), informa a **quantidade de pratos** (quantas pessoas vão comer), marca se é **🍽️ Consumir no local** ou **🛍️ Para levar** (dois botões grandes, padrão "no local" — aparece bem visível no cartão da cozinha, no cartão do churrasqueiro e no ticket impresso), monta o pedido no cardápio, coloca observação se quiser ("sem cebola") e toca em **Enviar pedido**. Depois da confirmação, o botão **➕ Novo pedido** volta pra grade de mesas. **Vários garçons podem usar ao mesmo tempo**, cada um no seu aparelho. No topo da tela do garçom fica a lista **"🔔 Prontos pra buscar"** (passo 6).
4. **Tela da cozinha:** um tablet/TV/computador fica aberto em `http://restaurante.local/cozinha`. Os pedidos aparecem **em sequência de chegada, com número bem visível: Pedido 1 = primeiro que chegou, Pedido 2, Pedido 3...** — o Pedido 1 é o próximo a sair. Cada cartão mostra mesa e quantidade de pratos (ex.: "Mesa 5 — 4 pratos"), itens, observação e tempo de espera. Pedido novo **apita e pisca** na tela (e no buzzer/LED do ESP32, se ligados). No topo fica o painel **"Soma pra separar"**: ele soma as quantidades de cada item em todos os pedidos pendentes (ex.: "Suco natural 400ml: 4x") e o **total de pratos pendentes**, pra equipe separar e preparar tudo de uma vez — a soma atualiza sozinha e diminui conforme os pedidos saem da fila.
5. **Tela do churrasco + alerta pra cozinha:** na churrasqueira fica outra tela (`http://restaurante.local/churrasco`), **individualizada por mesa**: **um cartão por mesa**, na ordem de chegada, um embaixo do outro — "1º Mesa 3" com os churrascos dela listados, depois "2º Mesa 5", e assim por diante — pra o churrasqueiro saber pra qual mesa está despachando. Cada cartão mostra a **quantidade de pratos** da mesa (ex.: "🍽️ 4 pratos") e os churrascos dela listados (só itens da categoria **Churrasco**, com a quantidade de cada um, bem grande, só pra leitura). No topo, o painel **"Soma pra separar"** soma cada carne que ainda falta em todas as mesas (ex.: "Alcatra na brasa: 3x") pra separar as peças de uma vez. Pedido novo com carne **apita e pisca** igual na cozinha. Cada cartão tem **um botão só: ✔ Despachar pra cozinha**. Quando o churrasco daquela mesa fica pronto, o churrasqueiro clica no botão, **o cartão sai da tela dele**, aparece o aviso verde ("Mesa X despachada — cozinha avisada") e, **na tela da cozinha, o cartão daquele pedido ganha um alerta vermelho bem visível — "🔥 Churrasco pronto — pode preparar o arroz!" — apitando e piscando**. É o sinal pra cozinha saber que é pra montar aquele pedido: preparar o arroz/acompanhamentos e montar o prato (o pedido continua pendente na cozinha até o passo 6).
6. **Cozinha chama, garçom busca:** quando o prato está montado, a cozinha toca em **✅ Pronto — pode vir buscar**. O cartão **sai da fila da cozinha** (os de trás sobem na sequência) e o pedido aparece na tela do garçom, na lista **"🔔 Prontos pra buscar"** no topo, com mesa e quantidade de pratos, **apitando e piscando** pra ele saber que pode ir buscar. O garçom retira o prato e toca em **Retirei** — aí o pedido some da lista dele e fica **concluído de vez**. Enquanto ninguém retira, o pedido fica visível na cozinha em **"🔔 Aguardando o garçom buscar"**.
7. O dono edita o cardápio (itens, preços, categorias) pela página de administração. Cardápio e pedidos ficam salvos na memória do ESP32 — **não se perdem se faltar energia**.
8. **Impressora térmica:** um computador ligado à impressorazinha (58 ou 80mm) fica com a tela `http://restaurante.local/impressora` aberta e **cada pedido novo imprime sozinho** (ticket com mesa, pratos, itens, observação, total e hora). Tem botão **Reimprimir** em cada pedido e chave pra desligar a impressão automática. Pra imprimir **sem abrir a janela de confirmação** toda vez, o Chrome desse computador deve ser aberto em **modo quiosque de impressão** (passo a passo abaixo).
9. **Relatório do dia:** no fim do expediente, o dono abre `http://restaurante.local/relatorio` (ou o botão **📊 Relatório do dia** dentro do admin) e vê o fechamento: **total vendido em R$, número de pedidos, ticket médio, ranking do que mais vendeu e total por mesa** — só pedidos concluídos, pelos **preços do momento de cada pedido** (mudar o cardápio depois não altera as vendas já feitas). Dá pra **imprimir**, **salvar em CSV** (abre no Excel) e, depois de salvar, tocar em **🌙 Fechar o dia** pra zerar os concluídos e começar o dia seguinte do zero (pendentes nunca são apagados).
10. **Rede de emergência:** se o ESP32 não conseguir entrar na rede do restaurante em ~20 segundos (roteador fora do ar, senha trocada...), ele abre uma rede Wi-Fi própria chamada **Restaurante-Config** pra equipe não ficar sem sistema: é só conectar nela e abrir `http://192.168.4.1` — cai na mesma página inicial, com os 5 botões. Ele continua tentando voltar pra rede do restaurante a cada 15 segundos e, quando consegue, a rede de emergência desliga sozinha.

## Antes de gravar: veja a demonstração

Abra os arquivos `demo-garcom.html`, `demo-cozinha.html`, `demo-churrasco.html`, `demo-impressora.html` e `demo-admin.html` (cardápio + relatório do dia) no celular ou computador (é só tocar/clicar neles). São as mesmas telas do sistema, com dados de exemplo — ótimo pra mostrar pro dono do restaurante antes de fechar a venda. Nas demos tem botões de simulação pra ver o fluxo inteiro: **"Simular pedido novo"** e **"🔥 Simular churrasco pronto"** na cozinha (o alerta do arroz), **"➕ Simular cozinha chamando"** na tela do garçom (o pedido aparece em "Prontos pra buscar") e **"Simular pedido novo"** no churrasco.

## Como gravar no ESP32

1. Instale a **Arduino IDE** e o pacote de placas **ESP32** (Ferramentas → Placa → Gerenciador de Placas → buscar "esp32" da Espressif).
2. Instale a biblioteca **ArduinoJson** (Ferramentas → Gerenciar Bibliotecas → buscar "ArduinoJson", do Benoit Blanchon, versão 7.x). É a única biblioteca externa; o resto já vem com o pacote ESP32.
3. Abra o arquivo `restaurante-esp32.ino`.
4. **⚠️ Antes de enviar, configure a rede do restaurante:** no topo do sketch, troque `WIFI_SSID` pelo nome da rede Wi-Fi do restaurante e `WIFI_SENHA` pela senha dela. (Aproveite e confira `NUM_MESAS` se o restaurante tiver mais ou menos de 20 mesas — se mudar, mude também o `TOTAL_MESAS` no JS da página do garçom, pra grade mostrar a quantidade certa.)
5. Em Ferramentas, selecione:
   - **Placa:** `ESP32 Dev Module`
   - **Porta:** a porta COM do seu ESP32
   - **Partition Scheme:** qualquer um (o padrão serve)
6. Clique em **Enviar** (seta →). Se der erro de conexão, segure o botão **BOOT** do ESP32 durante o início do envio.
7. Abra o Monitor Serial (115200) pra confirmar: ele mostra a conexão na rede, o **IP** do ESP32 e os endereços das telas.

Não precisa enviar nenhum arquivo extra: as páginas HTML vão embutidas no programa, e o cardápio de exemplo é criado sozinho na primeira vez.

## Como usar no restaurante

Todo mundo fica na **rede Wi-Fi normal do restaurante** — a mesma de sempre. Nada de trocar de rede pra pedir.

| Quem | O que faz |
|---|---|
| Todos (primeira vez) | Abrem `http://restaurante.local` e tocam no botão da sua estação: **Garçom**, **Cozinha**, **Churrasco** ou **Admin**. Depois salvam o endereço da sua tela nos favoritos / na tela inicial do aparelho |
| Garçom | Abre `http://restaurante.local/garcom` no celular/tablet, escolhe a mesa e faz o pedido; quando a cozinha chama, o pedido apita em **🔔 Prontos pra buscar** — ele busca e toca em **Retirei** |
| Cozinha | Abre `http://restaurante.local/cozinha` — deixa a tela aberta o tempo todo; no alerta **🔥 Churrasco pronto — pode preparar o arroz!** monta o prato e toca em **✅ Pronto — pode vir buscar** |
| Churrasqueiro | Abre `http://restaurante.local/churrasco` — um cartão por mesa, na ordem de chegada, com a quantidade de pratos e as carnes de cada mesa; ficou pronto, clica em **✔ Despachar pra cozinha**, o cartão sai da tela dele e a cozinha é avisada sozinha |
| Dono/gerente | Abre `http://restaurante.local/admin` pra editar o cardápio e `http://restaurante.local/relatorio` pro fechamento do dia |
| Computador da impressora | Abre `http://restaurante.local/impressora` e deixa a tela aberta — pedido novo imprime sozinho na térmica |

Endereços:
- **Página inicial (escolha da estação):** `http://restaurante.local/`
- **Tela do garçom:** `http://restaurante.local/garcom`
- **Tela da cozinha:** `http://restaurante.local/cozinha`
- **Tela do churrasco:** `http://restaurante.local/churrasco`
- **Administração do cardápio:** `http://restaurante.local/admin`
- **Impressora térmica:** `http://restaurante.local/impressora`
- **Relatório do dia:** `http://restaurante.local/relatorio`

> 💡 **Se `restaurante.local` não abrir** em algum aparelho (alguns Androids e roteadores não gostam de mDNS), use o **IP** do ESP32 no lugar: ex. `http://192.168.0.50/cozinha`. O IP aparece no Monitor Serial ao ligar. Melhor ainda: **reserve um IP fixo pro ESP32 no roteador** (configuração "DHCP reservado" / "reserva de endereço", usando o MAC do ESP32) — assim o endereço nunca muda, mesmo desligando e ligando. Vale colar uma etiquetinha no ESP32 com os endereços.
>
> 💡 Nas telas do garçom, da cozinha e do churrasco, a tela abre com um botão grande **"🔊 Toque aqui para ativar o som"**. Toque nele uma vez ao abrir (ouça o bip de teste) — o navegador só libera áudio depois desse toque. Depois disso os apitos de pedido novo, churrasco pronto e chamado pra buscar tocam sozinhos. Se a tela ficar muito tempo apagada e o som parar, toque em qualquer lugar da tela pra reativar.
>
> 💡 O ESP32 precisa ficar num lugar onde o Wi-Fi do restaurante pegue bem (perto do roteador, sem ficar escondido atrás de geladeira/forno). Como ele usa a rede da casa, o alcance é o alcance do roteador — os garçons acessam de onde a rede alcançar.

### E se a rede do restaurante cair?

O ESP32 abre sozinho a rede de emergência **Restaurante-Config** (sem senha). A equipe conecta nela e abre `http://192.168.4.1` — cai na mesma página inicial, com os 5 botões (ou usa direto `http://192.168.4.1/garcom`, `/cozinha` etc.). Quando a rede do restaurante voltar, o ESP32 reconecta sozinho e a rede de emergência desliga — aí é só voltar pros endereços normais. Se a emergência ficar ligada direto, provavelmente o nome/senha da rede no sketch estão errados ou o sinal está fraco onde o ESP32 está.

## Editando o cardápio

Abra a página inicial `http://restaurante.local`, toque em **⚙️ Admin**, ou abra direto `http://restaurante.local/admin` (na rede do restaurante):

- Edite nome, preço e categoria de cada item direto na tabela.
- **+ Adicionar item** cria um item novo; **✖** remove.
- Desmarque **Disponível** pra esconder um item que acabou, sem apagar.
- Clique em **💾 Salvar cardápio** — vale na hora e fica salvo mesmo desligando.

> 🔥 **Categoria do churrasco:** os itens cuja categoria é **Churrasco** são os que aparecem na tela do churrasco (`/churrasco`), listados no cartão da mesa. Acompanhamentos como o **Arroz baião** ficam na categoria **Acompanhamentos** e aparecem só na cozinha — é ela que prepara quando o churrasco da mesa completa. O nome da categoria precisa ser exatamente esse (com a mesma escrita). Pra usar outro nome (ex.: "Carnes na brasa"), mude a constante `CATEGORIA_CHURRASCO` no topo do sketch e grave de novo.
>
> ⚠️ Se o ESP32 já tinha um cardápio salvo de uma versão anterior, os itens de churrasco de exemplo não entram sozinhos — cadastre as carnes pelo `/admin` com a categoria **Churrasco**.

## Impressora térmica (ticket de cada pedido)

Deixe um **computador ligado à impressora térmica** (58 ou 80mm) com a tela `http://restaurante.local/impressora` aberta o tempo todo. Quando o garçom envia um pedido, o ticket **imprime sozinho**: número do pedido, mesa, quantidade de pratos, itens com quantidades e valores, observação, total e hora. Na tela dá pra escolher o papel (**58mm ou 80mm**), desligar a impressão automática e **reimprimir** qualquer pedido. Pedido já impresso fica marcado (✔) e não imprime de novo se a página recarregar; se o computador ficar desligado um tempo, ao abrir a tela ele imprime os pedidos que ainda estavam aguardando.

### Imprimir sem janela de confirmação (Chrome em modo quiosque) — Windows

Normalmente o navegador abre a janela "Imprimir" a cada ticket. Pra imprimir direto, sem clicar em nada, abra o Chrome com a opção `--kiosk-printing`:

1. Instale a impressora térmica no Windows e deixe ela como **impressora padrão** (Configurações → Bluetooth e dispositivos → Impressoras e scanners → sua térmica → "Definir como padrão"). Confira se imprime a página de teste do Windows.
2. Na área de trabalho, clique com o botão direito → **Novo → Atalho**.
3. No campo do local, cole (trocando pelo endereço real, se usar IP):
   `"C:\Program Files\Google\Chrome\Application\chrome.exe" --kiosk-printing http://restaurante.local/impressora`
   (Se o Chrome estiver em outra pasta, ajuste o caminho — botão direito no atalho atual do Chrome → Propriedades mostra onde ele está.)
4. Dê um nome pro atalho, ex.: **Impressora Pedidos**, e conclua.
5. Abra o sistema **sempre por esse atalho**. O Chrome abre já na tela da impressora e cada pedido novo sai no papel direto, sem janela de confirmação.
6. Pra o computador já ligar pronto: aperte `Win + R`, digite `shell:startup`, Enter, e copie o atalho pra dentro dessa pasta — ele abre sozinho quando o Windows inicia.

> 💡 O modo quiosque de impressão vale pra aquele Chrome aberto pelo atalho. Se abrir o Chrome do jeito normal, a janela de confirmação volta a aparecer. Deixe o computador sem suspender/hibernar (Configurações → Sistema → Energia) pra não parar de imprimir no meio do expediente.

## Relatório do dia (fechamento)

No fim do dia, abra `http://restaurante.local/relatorio` (ou **⚙️ Admin → 📊 Relatório do dia**):

- **Total vendido em R$**, **número de pedidos** e **ticket médio** — só entram pedidos **concluídos** (o garçom já retirou), pelos **preços gravados no momento de cada pedido**. Se você mudar o preço no cardápio no meio do dia, as vendas anteriores continuam com o preço antigo, do jeito certo.
- **🏆 O que mais vendeu:** quantidade e total de cada item, do maior pro menor.
- **🪑 Total por mesa** e a lista dos pedidos concluídos com hora.
- **🖨️ Imprimir relatório** — layout limpo, serve em impressora comum ou na térmica.
- **💾 Salvar relatório (CSV)** — baixa um arquivo `relatorio-AAAA-MM-DD.csv` que abre no Excel/Google Planilhas, pra guardar o histórico fora do ESP32.
- **🌙 Fechar o dia** — depois de salvar/imprimir, apaga os pedidos concluídos e o dia seguinte começa do zero. Ele pede confirmação e **nunca apaga pedido pendente** ou aguardando retirada.

**Hora certa:** quando o ESP32 está na rede do restaurante **com internet**, ele sincroniza a hora sozinho (NTP, fuso de Fortaleza/Brasília, UTC-3) e carimba cada pedido — o relatório conta só os pedidos **de hoje**. Se a rede não tiver internet, o sistema funciona igual, mas o relatório mostra os concluídos **desde o último fechamento** e avisa na tela. Nesse caso, feche o dia toda noite pra não misturar os dias.

## Buzzer e LED de aviso (opcional)

Pra cozinha ouvir o pedido novo mesmo longe da tela, ligue um buzzer e/ou LED no ESP32:

```
Buzzer ativo 5V:   +  -> GPIO 25      -  -> GND
LED:               GPIO 26 -> resistor 220Ω -> perna longa do LED
                   perna curta do LED -> GND
```

Os dois piscam/apitam por ~2 segundos quando entra pedido novo, quando o churrasqueiro confirma as carnes (aviso pra cozinha) e quando a cozinha chama o garçom pra buscar. Pra mudar os pinos ou desligar, edite o topo do sketch (`PINO_BUZZER`, `PINO_LED`, `USAR_BUZZER_LED`).

> ⚠️ Use **buzzer ativo** (o que apita só ligando no 5V/3V3). Buzzer passivo precisa de sinal PWM e não apita direito nesse esquema simples. Se o buzzer for de 5V e apitar fraco no GPIO (3,3V), ligue usando um transistor (BC547: GPIO → resistor 1kΩ → base; coletor no − do buzzer; + do buzzer no 5V/VIN; emissor no GND).

## Configurações no topo do sketch

| Opção | O que faz |
|---|---|
| `WIFI_SSID` / `WIFI_SENHA` | Nome e senha da **rede Wi-Fi normal do restaurante** — troque antes de gravar |
| `NOME_MDNS` | Nome do endereço fácil: `http://restaurante.local` (padrão: `"restaurante"`) |
| `AP_EMERGENCIA_NOME` | Nome da rede de emergência (padrão: `"Restaurante-Config"`) |
| `NUM_MESAS` | Quantidade de mesas na grade do garçom (padrão: 20; se mudar, mude também o `TOTAL_MESAS` no JS da página do garçom) |
| `PINO_BUZZER` / `PINO_LED` | Pinos do aviso físico |
| `USAR_BUZZER_LED` | `false` desliga o aviso físico |
| `CATEGORIA_CHURRASCO` | Categoria do cardápio que vai pra tela do churrasco (padrão: `"Churrasco"`; precisa ser igual à categoria cadastrada no `/admin`) |

## Lista de materiais

| Item | Preço aprox. |
|---|---|
| ESP32 DevKit (placa de desenvolvimento) | R$ 35–55 |
| Fonte USB 5V (carregador de celular) + cabo | R$ 15–25 |
| Buzzer ativo 5V (opcional) | R$ 3–6 |
| LED + resistor 220Ω (opcional) | R$ 1–2 |
| Caixinha plástica pra acomodar | R$ 10–20 |
| **Total** | **R$ 65–110** |

As telas usam os celulares/tablets dos garçons e um tablet/TV/computador da cozinha que o restaurante já tenha — qualquer aparelho com navegador serve, conectado na rede da casa.

## Ideias de venda 💰

- **Custo seu:** ~R$ 100 de material + seu tempo de instalação/configuração.
- **Preço sugerido pro restaurante:** R$ 600 a R$ 1.200 instalado (ESP32 na caixinha conectado na rede da casa, cardápio cadastrado, telas configuradas nos aparelhos da equipe e treinamento rápido). Sistemas comerciais de pedidos cobram mensalidade; o seu é **pagamento único, sem mensalidade** — esse é o argumento de venda.
- **Extras pra cobrar à parte:** tablet dedicado pra cozinha/churrasco, mais mesas, cardápio com fotos, senha na página de administração, fechamento de conta por mesa com divisão.
- **Manutenção:** ofereça um plano opcional de R$ 50–100/mês pra ajustes de cardápio e suporte — renda recorrente.

## Limitações honestas

- **Depende da rede do restaurante:** o sistema roda na rede local — não precisa de internet, mas precisa do roteador ligado e com sinal bom onde o ESP32 e a equipe estão. Se a rede cair, entra a rede de emergência do próprio ESP32 (alcance menor, só perto dele).
- **Endereço `restaurante.local`:** funciona na maioria dos aparelhos, mas alguns Androids/roteadores não resolvem mDNS. Plano B: usar o IP do ESP32, de preferência reservado fixo no roteador (explicado acima).
- **Sem pagamento no sistema:** o garçom lança o pedido pelo sistema e o cliente paga do jeito de sempre (caixa, Pix, maquininha). Não há integração com pagamento nem fechamento de conta por mesa.
- **Horário:** com internet na rede, o ESP32 sincroniza a hora (NTP, UTC-3) e carimba os pedidos pro relatório e pro ticket. Sem internet, ele não sabe a data/hora — as telas mostram "há X minutos" (tempo de espera) e o relatório conta desde o último fechamento, avisando na tela.
- **Segurança:** a página `/admin` não tem senha — qualquer pessoa na rede do restaurante que souber o endereço poderia abrir (inclusive cliente, se a rede for a mesma dos clientes). Na prática o risco é baixo, mas o ideal é o sistema ficar numa rede só da equipe (muitos roteadores têm rede de convidados separada — deixe os clientes nela e a equipe na principal). Senha no admin é um extra fácil de adicionar depois.
- **Pedidos guardados:** o sistema lembra os últimos 400 pedidos (pendentes e prontos pra buscar nunca são apagados). O relatório do dia mora nessa memória: **salve o CSV toda noite** antes de fechar o dia — o ESP32 não é um histórico de vendas de longo prazo.
