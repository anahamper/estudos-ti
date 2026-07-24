Introdução a Hardware e Software 
~ Minhas anotações e pequenos resumos,para fixar na memória~😅

Um sistema computacional é um conjunto de dispositivos aletronicoa
Hardware: Capaz de processar informações de acordo com um programa (Software)
é a parte física,tudo que se pode tocar e onde o usuario vai mecher atraves dos periféricos (mouse,teclado,etc.)
Software: é a parte abstradade do sistema,feita de instrucoes e linguagem de programação,que codifica e executa (manda no hardware)
 
SISTEMA OPERACIONAL: É a parte lógica do computador,é o intermediario entre o usuario e o computador 
(executa rotinas,usa os recursos de processamento,memoria e armazenamento)
Aplicativos:Sao os softwares que rodam funções específicas 
(editor de texto,processador de dados,etc.) podem vir junto ou aceessar pela web

COMPONENTES INTERNOS: HD(HardDisk) É o principal dispositivo de armazenamento interno,guarda os dados de forma permanente e tem vários tipos, com capacidade e desempenho diferentes. 
! Os diacos evoluiram para SSD(Solid State Drive) que é menor,sem partes moveis ou mecanicas e usa memória  flash(mesma dos pen-drives) por isso é mais rápido 
PROCESSADOR: É o cerebro do computador,faz o processamento dos dados. Precisa de um cooler(fan) para nao superaquecer
MEMÓRIA RAM:É a que envia instruções para o processador sobre os dados que precisam ser processados                                                    
diferente do hd ela é temporária (apaga tudo quando reinicia/desliga)
Função principal: deixar o processamento mais rápido, agilizando o acesso a dados usados recente
PLACA DE VÍDEO: Cuida da imagem exibida no monitor
tem a ONBORARD(integrada/embarcada na placa-mae) ou OFFBOARD(compra a parte,é conectada por slots,é mais potente,mais qualidade gráfica
FONTE DE ALIMENTAÇÃO: da energia 
PLACA-MÃE: É o componente que conecta tudo (os componentes internos e externos do computador,se comunicacam através de
portas:USB(dispositivo movel de armazenamento) PS2(dispositivos de entrada(mouse,teclado))
HDMI/VGA/DVI (saída de video para monitor) cada um entrega um tipo de qualidade de imagem 

COMPONENTES EXTERNOS: são os componentes que ficam fora da placa mãe os PERIFÉRICOS: Entrada:teclado,mouse,scanner. Saída:Impressora

Ainda sobre MEMORIAS RAM/SDRAM/DDR
SDRAM= memória síncrona, trabalha sincronizada com um sinal de clock (tipo um "pisca"elétricoem intervalos regulares,um cronômetro que organiza as ações do processador,memória etc)
Clock é medido em Hz(ciclos por segundo). Quanto maior o clock, mais rápido o trabalho.
•DDR= Double Data Rate (taxa de dados dupla) por isso são mais rápidas que as memórias antigas, transferem o dobro de dados por pulso de clock no mesmo desempenho.
•Existem as versões DDR1, DDR2, DDR3, DDR4 e DDR5. Cada versão nova = mais velocidade/ frequência, menos consumo de energia e mais capacidade de armazenamento.
 ! As versões nao sao compativeis entre sí(ex. um pente DDR4 nao encaixa numa placa mae q só aceita DD3
! O número no nome é o dobro do clock externo real da memória. Ou seja, uma DDR4-2133 na verdade trabalha a 1.067 MHz por fora
! A memoria vai trabalhar de acordo com a capacidade do controlador de memoria do processador(se ele so aceita memorias menor,vai rodar mais devagar

SLOTS 
DE MEMÓRIA: variam entre placas-mae e cada uma com sua própria configuração e compatibilidade. Não é recomendado misturar tipos diferentes de memória ao mesmo tempo no PC 
pode dar problema de reconhecimento e o hardware não funcionar direito.
SLOTS DE EXPANSÃO: servem pra adicionar mais funções ao computador (ex: uma placa de vídeo ou de som melhor que a original).Também variam conforme a tecnologia suportada.
   Tipos de slot de expansão (por ordem de evolução):
 l.ISA— o mais antigo
 2.PCI— surgiu em 1990, criado pela Intel
 3.AGP- específico pra vídeo, permitia usar 2 placas com melhor desempenho
 4.PCIe- o mais moderno e rápido. Tem versões como o PCI Express x16, com melhor desempenho na transmissão de dados
Instalado em pares que permitem alta velocidade com uso de duas placas,além de custo menor.Fabricantes: Intel e AMD.

SOCKET: É a conexão do processador com a placa mãe,garante que todos os pinos fiquem  contato e placa mae funcione corretamente.
CHIPSET: grupo de componentes eletrônicos (num circuito de baixa capacidade) usado pra gerenciar o fluxo de dados entre processador,memória e periféricos
Geralmente fica na placa-mãe
! Todo chipset é dividido em duas partes:
PONTE NORTE:controla os componentes internos mais rápidos(processador,memória,placa de vídeo e pentes de memória RAM.Também envia informações pro disco rígido
PONTE SUL: controla os demais componentes,incluindo dispositivos de entrada e saída,o disco rígido,portas de comunicação e slots de expansão.

 SOBRE PORTAS DE COMUNICAÇÃO: FÍSICAS:(do hardware,entrada de dados) USB,Serial(impressoras) e PS2(mouse/teclado)
LÓGICAS:(comunicação do sistema) TCP e UDP,q transportam informações dentro das aplicações

 BIOS
=Basic Input/Output System
É o programa que configura os componentes do computador e inicializa o sistema operacional
Permite escolher a ordem de boot (USB,DVD ou HD)ou seja,de onde o PC vai carregar o sistema
Permite desabilitar dispositivos e ajustar configurações do sistema
Acesso geralmente pelas teclas F2 ou Delete

   ARMAZENAMENTO,REPRESENTAÇÃO E VIRTUALIZAÇÃO 
 
Armazenamento: reunir e conservar dados. (DISPOSITIVOS DE ARMAZENAMENTO:CD,DVD e atual HD,SSD e disp. moveis USB,pen drive e hd externo (conectado via usb))
Representação: usar dados para comunicação e programação. (Armazenam e manipulam informação usando números binários(0 e 1),chamados de bits.
É a base da “linguagem” que os computadores usam pra funcionar.Um conjunto de 8 bits forma 1 byte.
Virtualização: aplicar dados com o fim de utilizar programas sem precisar de um componente físico. (Um servidor físico virtualiza: memória,processador,armazenamento,rede,
sistema operacional,dados e aplicativos resultando em várias máquinas isoladas entre si,sem desperdiçar recursos (evita subutilização)
!A virtualização evita desperdício de processamento,melhora custo/espaço/energia. É o conceito por trás da computação em nuvem (Cloud Computing)


   PREVENÇÃO E MANUTENÇÃO 
Pra manter a qualidade e o bom funcionamento do computador é necessário fazer monitoramento e manutenção preventiva, tanto no hardware quanto no software e manter a máquina sempre limpa,
não deixar ligada por muito tempo à toa,evitar umidade etc. Além da manutenção física,existem configurações que não são feitas diretamente pelo usuário,mas influenciam o funcionamento,no caso a BIOS
que identifica todos os componentes ligados à placa-mãe e guarda no CMOS os parâmetros de configuração (setados pelo menu setup) Ela também controla as unidades de disco e a ordem de boot.

   SEGURANCA DA INFORMAÇÃO 
Pilares
Disponibilidade: rede/sistema sempre no ar (uptime). usa equipamentos para evitar interrupções,essencial para produção da empresa
Confidencialidade: impede acesso não autorizado aos dados. Usa criptografia (ex: BitLocker em notebooks) Se a senha for descoberta,a proteção é desabilitada,expondo dados e sistema.
Integridade: ligada à confidencialidade. Para alterar uma informação,o atacante geralmente precisa primeiro quebrar a confidencialidade.

AMEAÇAS 
Phishing: "Pesca" informações que trafegam pela rede utilizando o e-mail (fingem ser de banco/empresa,usam do engano e a vitima acaba cedendo dados e senhas
Hoax: noticia falsa(fake news) q engana o usuario a clicar em links maliciosos e o propio acaba repassando para demais pessoas
Malware: software malicioso,executado pra fins ilícitos ou maliciosos
  Vírus: se anexa a um arquivo e precisa de uma ação do usuário para se propagar
 Worm: se propaga sozinho, explora falhas ativas e se espalha pela rede sem precisar de ação do usuário
 Spyware: espiona e monitora atividade,sem que o usuário perceba
 Adware: exibe propagandas indesejadas,pode vir acoplado a outros programas
 Cavalo de Troia (Trojan): se passa por algo útil/legítimo,mas abre brechas de segurança no sistema


