# função para validar resposta
def resposta_sn(pergunta: str) -> bool:
    while True:
        resp = input(pergunta).strip().lower()
        if resp == 's':
            return True
        elif resp == 'n':
            return False
        else:
            print('Resposta inválida! Digite apenas S ou N.')


# defini as variáveis
a_cs: int = 0
a_ad: int = 0
a_ir: int = 0

print('''Seja bem vindo! vamos realizar um teste e verificar qual área combina mais com o seu perfil.
Obs: responda com [S/N]''')
print('_' * 60)
input('Aperte ENTER para começar')


# Cibersegurança
if resposta_sn('Você se interessa por proteger sistemas contra ataques? [S/N] '):
    a_cs += 1

if resposta_sn('Você gostaria de aprender como descobrir vulnerabilidades em softwares? [S/N] '):
    a_cs += 1

if resposta_sn('Acha importante proteger dados e informações pessoais? [S/N] '):
    a_cs += 1

if resposta_sn('Você se imagina trabalhando com criptografia? [S/N] '):
    a_cs += 1


# Análise de Dados
if resposta_sn('Gosta de analisar números para tomar decisões? [S/N] '):
    a_ad += 1

if resposta_sn('Tem curiosidade sobre como grandes empresas usam dados? [S/N] '):
    a_ad += 1

if resposta_sn('Se interessa por inteligência artificial e aprendizado de máquina? [S/N] '):
    a_ad += 1

if resposta_sn('Gosta de descobrir padrões em conjuntos de dados? [S/N] '):
    a_ad += 1


# Infraestrutura de redes
if resposta_sn('Tem interesse por montar e configurar redes de computadores? [S/N] '):
    a_ir += 1

if resposta_sn('Gosta de entender como a internet funciona? [S/N] '):
    a_ir += 1

if resposta_sn('Acha interessante trabalhar com servidores e sistemas? [S/N] '):
    a_ir += 1

if resposta_sn('Tem paciência para resolver problemas técnicos? [S/N] '):
    a_ir += 1


#resultado
maior: int = max(a_cs, a_ad, a_ir)

if a_cs == a_ad == a_ir:
    print('Empate entre: Cibersegurança, Análise de Dados e Infraestrutura de redes, com', maior, 'pontos!')
elif a_cs == maior and a_ad == maior:
    print('Empate entre: Cibersegurança e Análise de Dados, com', maior, 'pontos!')
elif a_cs == maior and a_ir == maior:
    print('Empate entre: Cibersegurança e Infraestrutura de redes, com', maior, 'pontos!')
elif a_ad == maior and a_ir == maior:
    print('Empate entre: Análise de Dados e Infraestrutura de redes, com', maior, 'pontos!')
elif a_cs == maior:
    print('Sua área de maior afinidade é Cibersegurança com', maior, 'pontos!')
elif a_ad == maior:
    print('Sua área de maior afinidade é Análise de Dados com', maior, 'pontos!')
else:
    print('Sua área de maior afinidade é Infraestrutura de redes com', maior, 'pontos!')