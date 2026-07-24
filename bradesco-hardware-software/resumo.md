Introdução a Hardware e Software

~Minhas anotações e resumos,para fixar na memória 😅

   Um sistema computacionalé um conjunto de dispositivos eletrônicos (Hardware) capaz de processar informações de acordo com um programa (Software).

•	*Hardware:* é a parte física, tudo que se pode tocar e onde o usuário vai mexer através dos periféricos (mouse, teclado, etc.)
	
•	*Software:* é a parte abstrata do sistema, feita de instruções e linguagem de programação, que codifica e executa (manda no hardware)

    Sistema Operacional
É a parte lógica do computador, é o intermediário entre o usuário e o computador. Executa rotinas, usa os recursos de processamento, memória e armazenamento.
Aplicativos: são os softwares que rodam funções específicas (editor de texto, processador de dados, etc.). Podem vir junto com o sistema operacional ou serem acessados pela web.

    Componentes Internos
 •	*HD(Hard Disk):* é o principal dispositivo de armazenamento interno, guarda os dados de forma permanente e tem vários tipos, com capacidade e desempenho diferentes.
   ! Os discos evoluíram para SSD (Solid State Drive),que é menor,sem partes móveis ou mecânicas e usa memória flash (mesma dos pen-drives), por isso é mais rápido.

•	*Processador:* é o cérebro do computador, faz o processamento dos dados. Precisa de um cooler (fan) para não superaquecer.

•	*Memória RAM:* é a que envia instruções para o processador sobre os dados que precisam ser processados. Diferente do HD, ela é temporária (apaga tudo quando reinicia/desliga). Função principal: deixar o processamento mais rápido, agilizando o acesso a dados usados recentemente.
•	*Placa de vídeo:* cuida da imagem exibida no monitor. Pode ser:

•	*Onboard:* integrada/embarcada na placa-mãe

•	*Offboard:* comprada à parte, conectada por slots, mais potente, mais qualidade gráfica

•	*Fonte de alimentação:* dá a energia.

•	*Placa-mãe:* é o componente que conecta tudo (os componentes internos e externos do computador se comunicam através dela), por meio de portas:
	
•USB: dispositivo móvel de armazenamento
•PS2: dispositivos de entrada (mouse, teclado)
•HDMI/VGA/DVI: saída de vídeo para monitor — cada um entrega um tipo de qualidade de imagem

    Componentes Externos
São os componentes que ficam fora da placa-mãe: os periféricos.
	•	Entrada: teclado, mouse, scanner
	•	Saída: impressora

    Sobre- Memórias RAM / SDRAM / DDR
#SDRAM: memória síncrona, trabalha sincronizada com um sinal de clock (tipo um “pisca” elétrico em intervalos regulares, um cronômetro que organiza as ações do processador, memória etc). Clock é medido em Hz (ciclos por segundo). Quanto maior o clock, mais rápido o trabalho.

#DDR: Double Data Rate (taxa de dados dupla), por isso são mais rápidas que as memórias antigas — transferem o dobro de dados por pulso de clock no mesmo desempenho.
Existem as versões DDR1, DDR2, DDR3, DDR4 e DDR5. Cada versão nova = mais velocidade/frequência, menos consumo de energia e mais capacidade de armazenamento.
⚠️ As versões não são compatíveis entre si (ex: um pente DDR4 não encaixa numa placa-mãe que só aceita DDR3).
O número no nome é o dobro do clock externo real da memória. Ou seja, uma DDR4-2133 na verdade trabalha a 1.067 MHz por fora. A memória vai trabalhar de acordo com a capacidade do controlador de memória do processador (se ele só aceita memórias menores, vai rodar mais devagar).

    Slots
#de memória: variam entre placas-mãe, cada uma com sua própria configuração e compatibilidade. Não é recomendado misturar tipos diferentes de memória ao mesmo tempo no PC — pode dar problema de reconhecimento e o hardware não funcionar direito.

#Slots de expansão: servem pra adicionar mais funções ao computador (ex: uma placa de vídeo ou de som melhor que a original). Também variam conforme a tecnologia suportada.

Tipos de slot de expansão (por ordem de evolução):
  	1.	ISA — o mais antigo
   2.	PCI — surgiu em 1990, criado pela Intel
   3.	AGP — específico pra vídeo, permitia usar 2 placas com melhor desempenho
   4.	PCIe — o mais moderno e rápido. Tem versões como o PCI Express x16, com melhor desempenho na transmissão de dados. Instalado em pares que permitem alta velocidade com uso de duas placas, além de custo menor. Fabricantes: Intel e AMD.

    Socket e Chipset
#Socket: é a conexão do processador com a placa-mãe, garante que todos os pinos fiquem em contato e a placa-mãe funcione corretamente.

#Chipset: grupo de componentes eletrônicos (num circuito de baixa capacidade) usado pra gerenciar o fluxo de dados entre processador, memória e periféricos. Geralmente fica na placa-mãe.

Todo chipset é dividido em duas partes:
	•	Ponte Norte: controla os componentes internos mais rápidos (processador, memória, placa de vídeo e pentes de memória RAM). Também envia informações pro disco rígido.
	•	Ponte Sul: controla os demais componentes, incluindo dispositivos de entrada e saída, o disco rígido, portas de comunicação e slots de expansão.

    Portas de Comunicação
•	*Físicas* (do hardware, entrada de dados): USB, Serial (impressoras) e PS2 (mouse/teclado)
•	*Lógicas* (comunicação do sistema): TCP e UDP, que transportam informações dentro das aplicações

    *BIOS*
= *Basic Input/Output System*
É o programa que configura os componentes do computador e inicializa o sistema operacional.

•	Permite escolher a ordem de boot (USB, DVD ou HD) — ou seja, de onde o PC vai carregar o sistema

•	Permite desabilitar dispositivos e ajustar configurações do sistema

•	Acesso geralmente pelas teclas F2 ou Delete

     Armazenamento, Representação e Virtualização

*#Armazenamento:* reunir e conservar dados.
	•	Dispositivos de armazenamento: CD, DVD e atual HD, SSD e dispositivos móveis (USB, pen drive e HD externo, conectado via USB)

*#Representação:* usar dados para comunicação e programação.
	•	Os computadores armazenam e manipulam informação usando números binários (0 e 1), chamados de bits. É a base da “linguagem” que os computadores usam pra funcionar.
	•	Um conjunto de 8 bits forma 1 byte.

*#Virtualização:* aplicar dados com o fim de utilizar programas sem precisar de um componente físico.
	•	Um servidor físico virtualiza: memória, processador, armazenamento, rede, sistema operacional, dados e aplicativos, resultando em várias máquinas isoladas entre si, sem desperdiçar recursos (evita subutilização).
	•	A virtualização evita desperdício de processamento, melhora custo/espaço/energia. É o conceito por trás da computação em nuvem (Cloud Computing).

      Prevenção e Manutenção
Pra manter a qualidade e o bom funcionamento do computador é necessário fazer monitoramento e manutenção preventiva, tanto no hardware quanto no software: manter a máquina sempre limpa, não deixar ligada por muito tempo à toa, evitar umidade etc.
Além da manutenção física, existem configurações que não são feitas diretamente pelo usuário, mas influenciam o funcionamento — no caso, a BIOS, que identifica todos os componentes ligados à placa-mãe e guarda no CMOS os parâmetros de configuração (setados pelo menu setup). Ela também controla as unidades de disco e a ordem de boot.

      Segurança da Informação
   *#Pilares*
	•	*Disponibilidade:* rede/sistema sempre no ar (uptime). Usa equipamentos para evitar interrupções — essencial para produção da empresa.
	
  •	*Confidencialidade:* impede acesso não autorizado aos dados. Usa criptografia (ex: BitLocker em notebooks). Se a senha for descoberta, a proteção é desabilitada, expondo dados e sistema.
	
   •	*Integridade:* ligada à confidencialidade. Para alterar uma informação, o atacante geralmente precisa primeiro quebrar a confidencialidade.
    
   *#Ameaças*
	
•	Phishing: “pesca” informações que trafegam pela rede utilizando o e-mail (fingem ser de banco/empresa, usam do engano e a vítima acaba cedendo dados e senhas)
	
•	Hoax: notícia falsa (fake news) que engana o usuário a clicar em links maliciosos, e o próprio acaba repassando para demais pessoas
	
•	Malware: software malicioso, executado para fins ilícitos ou maliciosos
	
•	Vírus: se anexa a um arquivo e precisa de uma ação do usuário para se propagar
	
•	Worm: se propaga sozinho, explora falhas ativas e se espalha pela rede sem precisar de ação do usuário
	
•	Spyware: espiona e monitora atividade, sem que o usuário perceba
	
•	Adware: exibe propagandas indesejadas, pode vir acoplado a outros programas

•	Cavalo de Troia (Trojan): se passa por algo útil/legítimo, mas abre brechas de segurança no sistema