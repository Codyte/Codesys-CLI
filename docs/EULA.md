<!-- ====================== BEGIN NAV INDEX ====================== -->
<!-- NAV INDEX — auto-generated symbol map (refresh via the navindex skill: https://github.com/Codyte/navindex) -->
<!--   L24     390B  Contrato de licença de uso: CODESYS-CLI -->
<!--   L32     498B  1. Objeto -->
<!--   L40     584B  2. Propriedade -->
<!--   L49     617B  3. Restrições -->
<!--   L61     1.0K  4. Terceiros -->
<!--   L74     1.4K  5. Responsabilidade técnica -->
<!--   L94     595B  6. Garantia e limitação de responsabilidade -->
<!--   L102     13B  7. Dados -->
<!--   L104    436B  7.1 Licença definitiva: uma ativação, depois nenhuma conexão -->
<!--   L111    1.2K  7.2 Ativação: uma única requisição -->
<!--   L125    1.7K  7.3 Dados do cadastro de avaliação -->
<!--   L149    943B  7.4 Dados da compra -->
<!--   L161    492B  7.5 Operadores e tratamento fora do Brasil -->
<!--   L169    337B  7.6 O que nunca sai da máquina do Licenciado -->
<!--   L175    436B  7.7 Direitos do titular -->
<!--   L182    706B  7.8 Relatório de atrito (opcional) -->
<!--   L192    457B  8. Suporte e atualizações -->
<!--   L199    198B  9. Rescisão -->
<!--   L204    108B  10. Foro -->
<!-- ======================= END NAV INDEX ======================= -->

# Contrato de licença de uso: CODESYS-CLI

**Versão 2026-12.4.** Esta é a versão deste contrato que o Licenciado aceita no momento da compra.

**Licenciante:** START Automação Industrial Ltda, CNPJ 67.756.261/0001-07, Rua Francisco Hilário Rebelo, 52,
Ponte Grande, Lages/SC, CEP 88523-474.
**Licenciado:** a pessoa ou empresa indicada no campo `customer` do arquivo `codesys.lic`.

## 1. Objeto

O Licenciante concede ao Licenciado uma licença de uso do software CODESYS-CLI (o "Software"): não
exclusiva, intransferível e sem direito de sublicenciar. A licença vale somente para as máquinas
identificadas no arquivo `codesys.lic` (ou vinculadas a ele conforme este contrato) e até a data de validade
indicada nele, quando houver. A licença definitiva (R$ 850 por máquina) não expira; a licença de avaliação
gratuita vale por 14 dias corridos a partir da ativação.

## 2. Propriedade

O Software é integralmente proprietário. Todos os direitos sobre o Software — incluindo executáveis e
bibliotecas compiladas (`codesys.exe`, `Codesys.Core.dll`), scripts, documentação comercial, receitas em lote
e modelos — pertencem exclusivamente ao Licenciante e são protegidos pela Lei 9.609/1998 (Lei do Software) e
pela Lei 9.610/1998 (direitos autorais). Este contrato licencia apenas o uso nos termos aqui previstos e não
transfere nenhuma propriedade intelectual, nem concede qualquer licença de software livre sobre qualquer parte
do pacote.

## 3. Restrições

É proibido ao Licenciado:

- copiar, distribuir, publicar, revender, alugar, ceder ou emprestar o Software ou o arquivo `codesys.lic`;
- descompilar, desmontar ou fazer engenharia reversa do Software, exceto na medida em que a lei aplicável
  permitir expressamente;
- alterar, contornar, remover ou desativar a verificação de licença, o mecanismo de ativação ou a guarda de
  simulação local (`LoopbackGuard`);
- instalar ou usar a mesma licença de máquina única simultaneamente em mais de uma máquina;
- usar o Software para treinar modelos públicos ou criar produto concorrente.

## 4. Terceiros

O Software é um produto independente e não tem afiliação, autorização ou endosso da CODESYS GmbH nem de
nenhum fabricante OEM de distribuições baseadas em CODESYS (incluindo Altus Sistemas de Automação S.A.,
Schneider Electric, WAGO, WEG, ABB, Eaton, Festo, Turck, Lenze e Bosch Rexroth). O Software não inclui nem
redistribui nenhum binário, biblioteca, runtime SoftPLC ou componente da CODESYS GmbH ou de seus OEMs: o
Ring 0 opera sobre arquivos PLCopen XML TC6, texto estruturado (`.st`) e arquivos `.projectarchive` de forma
independente; o Ring 1 aciona a interface oficial de scripting headless (`--noUI --runscript=...`) da
instalação local de CODESYS V3.5 ou IDE OEM já licenciada pelo próprio Licenciado; o Ring 2 opera apenas
sobre o SoftPLC local de simulação e configuração OPC UA local. O Licenciado é responsável por manter suas
próprias licenças de CODESYS / IDE OEM e do agente de IA que escolher utilizar, bem como por cumprir os
termos dos respectivos fornecedores.

## 5. Responsabilidade técnica

O Software lê, compara, audita, gera, importa, compila e simula lógica de CLP IEC 61131-3 (POUs, GVLs, DUTs,
Structured Text, PLCopen XML, arquivos nativos e configuração OPC UA) que pode vir a ser empregada em
máquinas industriais, processos contínuos, sistemas de manufatura e instalações com impacto direto em
segurança operacional e patrimonial. O Licenciado é o único responsável por:

- revisar, compilar, simular e validar integralmente toda lógica de CLP, mapeamento de I/O, variáveis globais,
  estruturas de dados, alarmes e símbolos OPC UA antes de qualquer download em controlador físico ou entrada
  em operação;
- manter cópias de segurança atualizadas e controle de versão de todos os seus projetos `.project` e
  `.projectarchive`;
- utilizar o Software preferencialmente em cópias de teste e **nunca** executar `--apply` diretamente sobre
  projetos de produção sem cópia de segurança prévia.

Todo verbo de escrita do Software opera por padrão em modo simulação (*dry-run*), sem gravar alterações; a
gravação exige a opção explícita `--apply`. Os comandos de simulação online (Ring 2) aplicam a guarda
`LoopbackGuard`, recusando endereços IP de CLPs físicos e operando apenas em alvos locais de simulação. Ao
passar `--apply`, o Licenciado assume integralmente a alteração executada e os deveres desta seção.

## 6. Garantia e limitação de responsabilidade

O Software é fornecido no estado em que se encontra, sem garantia de adequação a uma finalidade específica,
nem garantia de ausência de falhas de programação ou de compatibilidade com futuras alterações unilaterais da
API de scripting do CODESYS V3.5 ou de IDEs OEM. Nos limites da lei, a responsabilidade total do Licenciante
fica limitada ao valor efetivamente pago pela licença. O Licenciante não responde por lucros cessantes,
danos a máquinas ou equipamentos, parada de planta ou produção, nem por quaisquer danos indiretos.

## 7. Dados

### 7.1 Licença definitiva: uma ativação, depois nenhuma conexão

A licença definitiva é ativada **uma única vez** pela internet, conforme a seção 7.2, e depois não envia
dado algum ao Licenciante. A validação passa a ser feita na máquina do Licenciado, por conferência de
assinaturas digitais, sem requisição de rede. Licença `codesys.lic` emitida para um `machineId` informado
pelo Licenciado dispensa a ativação.

### 7.2 Ativação: uma única requisição

A licença de avaliação e a licença definitiva não emitida para um `machineId` precisam de **uma ativação
pela internet**, feita na instalação ou na primeira execução. A requisição envia seis campos: a versão do
protocolo (`v`), o identificador da máquina (`machineId`, valor derivado por hash, que não identifica
pessoa), um hash do identificador da placa-mãe (`board`), o número de série da licença (`serial`), o tipo da
licença (`kind`: avaliação ou definitiva) e um número aleatório de uso único (`nonce`). A ativação de
licença definitiva envia também o conteúdo assinado do arquivo `codesys.lic` (`lic`), que o servidor
verifica antes de vincular a máquina; nenhum outro campo é enviado. Não são enviados nomes de arquivos ou
projetos, caminhos, nome de usuário, nome da máquina, código-fonte de CLP nem qualquer dado de engenharia. Ativado, o Software funciona sem internet. Nova
requisição só ocorre se o registro local da ativação (`%LOCALAPPDATA%\codesys-cli\activation.json`) for
perdido ou, na avaliação, se o registro de relógio (`%LOCALAPPDATA%\codesys-cli\lastseen` /
`HKEY_CURRENT_USER\Software\codesys-cli`) for perdido. Sem a ativação o Software não funciona.

### 7.3 Dados do cadastro de avaliação

Para receber uma licença de avaliação gratuita de 14 dias, o interessado informa um endereço de e-mail
corporativo. O Licenciante registra, desse cadastro:

| dado | para quê |
|---|---|
| endereço de e-mail e o domínio dele | identificar o cadastro e recusar endereços descartáveis |
| `machineId` | impedir que a mesma máquina abra um segundo período gratuito |
| número de série da licença de avaliação | ligar o cadastro à licença entregue |
| data e hora do cadastro e da ativação | delimitar o período gratuito de 14 dias |
| endereço IP de origem | conter abuso automatizado do cadastro |
| idioma da página do cadastro | enviar as mensagens de acompanhamento no idioma usado no pedido |
| resposta e comentário sobre o teste (quando enviados) | dar suporte e melhorar o Software |

A finalidade é impedir o uso repetido do período gratuito, conter abuso e acompanhar a avaliação (base legal:
legítimo interesse, art. 7º, IX, da Lei 13.709/2018 — LGPD). Para acompanhar a avaliação, o Licenciante pode
enviar ao e-mail cadastrado até duas mensagens por avaliação: uma de ajuda com a instalação e uma perto do
fim do teste, com pedido de opinião e o endereço de compra. Toda mensagem traz um link para não receber mais,
e as respostas são usadas apenas para dar suporte e melhorar o Software. Esta regra vale para os cadastros
feitos a partir desta versão. Fora isso, esses dados não são usados para publicidade nem compartilhados com
terceiros fora dos operadores da seção 7.5. **O endereço IP é apagado automaticamente após 90 dias**, por
rotina diária do próprio sistema. Os demais dados são mantidos enquanto durar a finalidade acima.

### 7.4 Dados da compra

Na compra de uma licença, o Licenciante registra o identificador do pedido, o endereço de e-mail do
comprador, o valor e a moeda, o identificador do pagamento devolvido pelo provedor, a versão desta EULA
aceita no momento da compra, a data e o endereço IP dessa aceitação, e a situação do pedido. Nenhum
identificador de máquina é pedido nem registrado na compra online: a licença definitiva se vincula sozinha
à primeira máquina em que for executada. O e-mail serve para entregar a licença e dar suporte; o registro
da aceitação comprova qual versão desta EULA foi aceita (base legal: execução do contrato, art. 7º, V, e
cumprimento de obrigação legal, art. 7º, II, da LGPD). Esses dados são mantidos pelos prazos legais
aplicáveis. O Licenciante não recebe nem armazena dados de cartão: o pagamento é processado pelo provedor
contratado, que atua como operador dos dados da transação.

### 7.5 Operadores e tratamento fora do Brasil

O Licenciante utiliza três fornecedores, cada um restrito à função indicada: hospedagem do site e dos
registros de licenciamento, envio dos e-mails de cadastro e entrega da licença, e processamento de
pagamentos. Esses fornecedores podem tratar os dados administrativos acima fora do território nacional, nos
termos do art. 33 da Lei 13.709/2018. Nenhum dado de engenharia ou projeto de CLP do Licenciado é enviado a
qualquer um deles.

### 7.6 O que nunca sai da máquina do Licenciado

Projetos `.project`, arquivos `.projectarchive`, exportações PLCopen XML, código Structured Text (`.st`),
bibliotecas `.library`, nomes de projetos, caminhos de arquivo, nome de usuário e nome da máquina nunca são
transmitidos em nenhuma das situações descritas nesta seção.

### 7.7 Direitos do titular

O titular pode pedir confirmação do tratamento, acesso, correção e exclusão dos dados pelo endereço
`carlos@startautomation.com.br`. Na exclusão de um cadastro de avaliação, o `machineId`, o número de série
e a data são mantidos de forma desvinculada do e-mail, por serem necessários para impedir a reabertura do
período gratuito; essa retenção residual não permite identificar o titular.

### 7.8 Relatório de atrito (opcional)

O comando `codesys feedback --apply` envia ao Licenciante um único arquivo Markdown escrito pelo
próprio Licenciado, junto com o arquivo `codesys.lic` que comprova a licença. O envio é sempre
voluntário: sem `--apply` o comando apenas mostra o texto exato que sairia da máquina, já com caminhos
de usuário, e-mails e chaves removidos. O conteúdo é de responsabilidade de quem envia; não inclua
dados de clientes nem de projetos confidenciais. O Licenciante guarda o relatório para corrigir e
melhorar o Software e o exclui a pedido, pela seção 7.7. Esta seção é a única exceção à seção 7.6,
e só ocorre por ação explícita do Licenciado.

## 8. Suporte e atualizações

Durante a validade da licença, o Licenciado recebe sem custo adicional as atualizações corretivas e
evolutivas publicadas pelo Licenciante para o Software, entregues como novo pacote ou via `codesys update`.
O arquivo `codesys.lic` continua válido na mesma máquina. Suporte técnico dedicado, prazos de resposta e
eventuais serviços adicionais seguem a proposta comercial ou o plano de suporte contratado em separado.

## 9. Rescisão

Qualquer violação deste contrato encerra a licença automaticamente. Nesse caso, o Licenciado deve cessar o
uso e apagar todas as cópias do Software e do arquivo `codesys.lic`.

## 10. Foro

Fica eleito o foro da comarca de Lages/SC para resolver qualquer questão sobre este contrato.
