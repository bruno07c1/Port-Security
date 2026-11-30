# Port security no Cisco Packet Tracer
Laboratório de segurança na camada 2. Um switch controla quais computadores podem usar as portas de acesso. As portas sem uso ficam numa VLAN vazia e desligadas.
Não há roteador. Os dois PCs estão na mesma VLAN e na mesma rede, então a comunicação acontece só pelo switch.
## Objetivo
Impedir que um equipamento não autorizado use a porta de um PC da rede e, ao mesmo tempo, fechar as portas que ninguém usa.
O que a prática cobre:
- VLAN de usuários e VLAN de descarte
- portas de acesso
- port security com limite de 1 MAC, sticky e `violation shutdown`
- portas não utilizadas desligadas
- teste de conectividade e teste de violação
## Topologia
```
PC1  --------  FastEthernet0/1  Switch
PC2  --------  FastEthernet0/2  Switch
```
| Equipamento | Função |
| --- | --- |
| 1 switch (portas FastEthernet e GigabitEthernet) | Aplica VLAN e port security |
| PC1 | Usuário legítimo |
| PC2 | Usuário legítimo |
| PC3 | Usado só no teste de violação, no lugar do cabo de uma das portas |
O cabo entre PC e switch é **Copper Straight-Through**. Cada porta do switch aceita um cabo só. Para testar outro PC na mesma porta, o cabo anterior é removido.
## Endereçamento
| Dispositivo | Porta | VLAN | Endereço | Máscara |
| --- | --- | --- | --- | --- |
| PC1 | FastEthernet0/1 | 10 Usuarios | 192.168.10.10 | 255.255.255.0 |
| PC2 | FastEthernet0/2 | 10 Usuarios | 192.168.10.11 | 255.255.255.0 |
| Demais portas | Fa0/3–Fa0/24, Gig0/1 e Gig0/2 | 999 Descarte | sem IP | — |
Não há gateway. A VLAN 999 não tem interface virtual nem endereço. Sem roteador entre as VLANs, um PC que caia na 999 não conversa com a VLAN 10.
## Configuração
Os comandos abaixo reproduzem o laboratório já validado. Ajuste o intervalo se o switch não tiver `FastEthernet0/24`.
### VLANs
```cisco
enable
configure terminal
vlan 10
 name Usuarios
vlan 999
 name Descarte
exit
```
### Portas dos PCs
```cisco
interface range FastEthernet0/1 - 2
 switchport mode access
 switchport access vlan 10
 switchport port-security
 switchport port-security maximum 1
 switchport port-security mac-address sticky
 switchport port-security violation shutdown
exit
```
`maximum 1` permite um único MAC por porta. `sticky` grava o primeiro MAC que enviar tráfego. `violation shutdown` coloca a porta em `err-disabled` quando aparece outro MAC.
O sticky só grava o MAC depois que o PC legítimo gera tráfego. O ping entre os dois PCs é esse tráfego.
### Portas sem uso
```cisco
interface range FastEthernet0/3 - 24
 switchport mode access
 switchport access vlan 999
 shutdown
exit
interface range GigabitEthernet0/1 - 2
 switchport mode access
 switchport access vlan 999
 shutdown
exit
end
write memory
```
`shutdown` é o que apaga o link. A VLAN 999 é a segunda trava: se alguém der `no shutdown` numa porta vazia, o equipamento continua fora da rede dos usuários.
## Como os PCs foram configurados
Em cada PC: **Desktop → IP Configuration → Static**.
- PC1: `192.168.10.10`, máscara `255.255.255.0`, gateway em branco
- PC2: `192.168.10.11`, máscara `255.255.255.0`, gateway em branco
## Testes
### Comunicação legítima
No PC1, **Desktop → Command Prompt**:
```text
ping 192.168.10.11
```
Resultado obtido: respostas do `192.168.10.11` (`Received = 4`).
No switch, o estado conferido foi:
```text
VLAN 10 Usuarios    Fa0/1, Fa0/2
VLAN 999 Descarte   Fa0/3 a Fa0/24, Gig0/1, Gig0/2
```
`show port-security interface FastEthernet0/2` ficou em `Secure-up`, com o MAC sticky daquela porta.
### Violação
1. Confirme que a porta já está `Secure-up` e que o MAC sticky apareceu.
2. Apague o cabo do PC legítimo (ferramenta **Delete**, o X da barra esquerda, em cima do cabo).
3. Ligue outro PC na mesma porta, com **Copper Straight-Through**.
4. Dê a esse PC um IP da mesma rede, por exemplo `192.168.10.13`.
5. Pingue `192.168.10.11`.
Resultado esperado: o ping falha, a bolinha fica vermelha e a porta vai para `Secure-shutdown` / `err-disabled`.
### Porta fechada
Ligar um cabo numa porta da VLAN 999 não sobe o link. Essas portas estão `administratively down`.
## Conferência
```cisco
show vlan brief
show ip interface brief
show port-security interface FastEthernet0/1
show port-security interface FastEthernet0/2
```
| Verificação | Esperado |
| --- | --- |
| Fa0/1 e Fa0/2 | VLAN 10, status `up`, port security `Secure-up` |
| Fa0/3–24, Gig0/1 e Gig0/2 | VLAN 999, `administratively down` |
| Ping 192.168.10.10 → 192.168.10.11 | `Received = 4` |
| Outro PC na porta já aprendida | `Secure-shutdown` |
Os links dos dois PCs ficam verdes. Logo depois de a porta subir, o primeiro ping pode dar `Request timed out` enquanto o spanning tree abre a porta. Um segundo ping, em seguida, deve responder.
## Recuperar uma porta em Secure-shutdown
`Secure-shutdown` significa que o port security derrubou a porta porque entrou um MAC diferente do gravado. `no shutdown` sozinho liga a porta e ela cai de novo.
