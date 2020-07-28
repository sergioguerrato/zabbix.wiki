## Configuração de dispositivo FortiGate em servidor Zabbix

### SNMP
Sempre que quisermos configurar um Host em nosso servidor Zabbix, precisamos primeiramente preparar o Servidor Host para enviar os dados para nosso servidor de monitoramento Zabbix.

```
"Simple Network Management Protocol (SNMP) é uma forma de diferentes dispositivos 
em uma mesma rede compartilharem informações um com o outro. Isso permite que 
dispositivos se comuniquem mesmo se eles tiverem hardwares diferentes e executarem 
diferentes sotfwares."

fonte: https://www.auvik.com/franklymsp/blog/network-basics-what-is-snmp/
```

### Configuração do FortiGate
No nosso caso, a Fortinet disponibiliza esse recurso em seus aparelhos FortiGates. Neste exemplo, trabalharemos com um FortiGate 100F, que são os que utilizamos em nossa rede de empresas.

Dentro do FortiGate, precisamos acessar `Rede -> Interface ->Rede Interna (lan)`, e habilitando o botão `SNMP`

![](https://i.imgur.com/J69ekKu.png)

Em seguida, precisamos estar ativando o Agente SNMP em `Sistema -> SNMP`, e criando uma nova comunidade.

![](https://i.imgur.com/gJzTKCZ.png)

Para criar a comunidade, deve ter em mente que, o nome que der a ela, será o mesmo a ser configurado na Template do Zabbix, para que haja a comunicação. 

O ip será o do seu servidor Zabbix seguido pela mascará de sub rede, no nosso caso 10.0.0.21 255.255.255.0

No meu exemplo deixo as portas padrões.

![](https://i.imgur.com/lMEgCik.png)

### Configuração do Zabbix

Pronto seu Host foi preparado para estar enviando as informações coletadas por ele, precisamos agora configurar nosso servidor Zabbix para recebe-las!

Para isso acessamos nosso servidor pelo endereço HTTP, no caso http://10.0.0.21/zabbix

#### Grupos

Como somos responsáveis por Fortigates de diversas lojas do Grupo, gosto de criar um Grupo de Hosts, onde nomeio de FORTIGATES e adiciono a ele todos os dispositivos que iremos configurar. Para isso é bem simples, basta ir em Configuração -> Grupo de Hosts

#### Templates

Em seguida, criaremos uma Template. Ela será responsável por fazer o link com a comunidade que criamos no Fortigate com o Zabbix, portanto será necessário criar uma Template para cada Host nesse caso.
Para cria-las, deve acessar `Configuração -> Templates -> Criar template`. 

Nomeamos a nova Template, associamos ela ao grupo Fortigate que tínhamos criados e, como ainda não criamos o Host não iremos associar, porém caso já houvesse algum pronto, poderia estar adicionando ele nessa tela. 

Agora precisamos estar criando as `Aplicações` e `Itens` para que nossa Template realmente funcione. `Itens`, são os tópicos que serão recebidos do Fortigate para monitorarmos no Zabbix e as `Aplicações` são como grupos, para estarmos organizando esses `Itens` por categorias. Por exemplo, em meu servidor Zabbix criei uma `Aplicação` nomeada `Fortinet Performance` e associei a ele 7 `Itens`, dentre eles, `Current RAM Usage`, `Current CPU Util`, `Used storage space`, entre outros. Dessa forma, pode estar configurando da maneira que preferir e escolhendo os dados que prefere receber para realizar o monitoramento.

Lembrando que ao criar o item, precisar associar uma chave para que ele puxe uma pré configuração no Zabbix. Segue algumas chaves que utilizo em meu monitoramento:
```
• fortinetCurrentConnections
• fortinetCurrentCPUUtil
• fortinetCurrentRAMUtil
• SysmFirmwareVersion
• fortinetUpTime
• fortinetUsedStorage-percent
• SysmSerialNumber
• icmpping
• fortinetTotalStorage
• fortinetUsedStorage

```

Antes de finalizar a template, deve ir na aba `Macros` e adicionar uma macro com o nome `{$SNMP_COMMUNITY}` e valor igual ao nome da comunidade criado no Fortigate, no caso `fortigate_company_1`.

Dessa forma,

![](https://i.imgur.com/aK6jpkz.png)

Em seguida, basta clicar em “Adicionar” e sua Template estará criada

#### Hosts

Agora chegou a hora de criarmos nosso Host, para isso precisamos ir em `Configuração -> Hosts ->Criar` Host.

Após nomear nosso novo host, iremos associá-lo ao grupo FortiGate e, por padrão vem configurado `Interfaces do Agente` com o ip `127.0.0.1`. Pode removê-lo e adicionar um novo em `INTERFACES SNMP`, onde o ip é o do seu servidor FortiGate e a porta é a padrão 161.

Na aba Templates, deve estar associando o seu host à template criada anteriormente. 

Então pode estar clicando em “Adicionar” para criar seu novo host.

Com todas as configurações realizadas, na aba `Configuração -> Hosts`, seu host deve aparecer dessa forma

![](https://i.imgur.com/Rpt0T4l.png)

### Problemas

Se o botão SNMP estiver vermelho, provavelmente será por alguma configuração errada no próprio FortiGate, que não estará permitindo comunicar corretamente.

Agora, caso passe alguns minutos e o botão do seu host não acenda, nem verde e nem vermelho. Deverá ser alguma falha na configuração do próprio Zabbix que não está reconhecendo os `Itens` a serem coletados.