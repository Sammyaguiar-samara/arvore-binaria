# arvore-binaria
apresentacao aula 03 de dezembro
#A ÁRVORE DO MAGO SILVANO
#Aventura interativa - Aula do Professor Malfatti
#Missão: codar a aplicação, usar a árvore da aula, subir para o GitHub e apresentar dia 03/12
#Como rodar: python main.py


HISTORIA = {
    "": {"texto": "Vc rec pergaminho d Mago Silvano: rdr apl., usar a árvore d aula, subir GitHub e apres dia 03 E aí?",
        "A": "Abrir o VS Code AGORA", "B": "Ver só um episódiozinho dessa série"},
    "A": {"texto": "Você abriu o VS Code. A Árvore está te olhando.",
        "A": "Usar a árvore d aula do jeitinho que o Silvano ensinou",
        "B": "Reinventar a árvore do zero porque 'eu sou diferenciada'"},
    "B": {"texto": "Você foi ver o episódio. Ele acabou.",
        "A": "Voltar para o código agora, com culpa", "B": "Só mais um episódio, jurooo"},
    "AA": {"texto": "Código rodou de primeira, milagre!",
        "A": "Criar a aplicação e testar", "B": "Enfeitar o código e deixar bonitinho antes de testar"},
    "AB": {"texto": "Sua árvore nova nasceu torta, igual árvore de Natal da Samara.",
        "A": "Consertar ela na marra", "B": "Fingir que é de propósito e chamar de 'árvore artística'"},
    "BA": {"texto": "Você voltou com culpa, mas o café acabou.",
        "A": "Codificar sem café, no modo guerreiro", "B": "Ir fazer café e rezar para não se distrair de novo"},
    "BB": {"texto": "Virou madrugada. Você está com olheira de panda.",
        "A": "Codificar na madrugada no modo pânico", "B": "Dormir e deixar para o dia 03/12 de manhã"},
    "AAA": {"texto": "Aplicação funcionando!",
        "A": "Subir para o GitHub agora", "B": "Deixar para subir depois, 'que é rapidinho'"},
    "AAB": {"texto": "Você enfeitou tanto que o código virou árvore de Natal.",
        "A": "Testar de verdade", "B": "Mostrar para os amigos antes de testar"},
    "ABA": {"texto": "Você consertou a árvore torta.",
        "A": "Testar com números pequenos", "B": "Jogar logo 1000 números para ver se aguenta"},
    "ABB": {"texto": "Você chamou de artística.",
        "A": "Criar uma história para justificar a arte", "B": "Assumir que errou e voltar para a árvore da aula"},
    "BAA": {"texto": "Codificando sem café, o sono bate.",
        "A": "Cochilo de 15 min", "B": "Lavar o rosto e continuar igual zumbi"},
    "BAB": {"texto": "Você foi fazer café.",
        "A": "Voltar direto para o quarto", "B": "Ficar batendo papo na cozinha com um fantasma"},
    "BBA": {"texto": "Codificando de madrugada no pânico.",
        "A": "Está quase pronto, só falta o GitHub", "B": "Está cheio de bug, mas finge que não viu"},
    "BBB": {"texto": "Você dormiu e acordou no dia 03/12!",
        "A": "Codificar correndo em 2 horas", "B": "Ir apresentar com a cara e a coragem e muita fé"},

   "AAAA": {"final": "MESTRE SUPREMO: Subiu no GitHub, testou tudo, fez um TED Talk. Silvano aplaudiu. Nota 10."},
    "AAAB": {"final": "QUASE PERFEITO: Lembrou no banho. Travou no 'árvore de busca busca'. Silvano riu e deu 9.5."},
    "AABA": {"final": "CAFÉ INFINITO: Virou 70% café, 30% código. Apresentou com olheira, mas rodou liso. Nota 9."},
    "AABB": {"final": "BUG DO BEM: Deu um bug gigante. Disse 'é de PROPÓSITO, modo surpresa'. Silvano acreditou."},
    "ABAA": {"final": "INVENTOR LOUCO: A árvore torta funcionou e nem você entendeu. Aprovado pela criatividade."},
    "ABAB": {"final": "CTRL+Z SALVADOR: Apagou tudo, restaurou do GitHub em 1 min. Apresentou chorando de alegria."},
    "ABBA": {"final": "LOOP INFINITO: Atrasou 1 min tentando deixar perfeito. Silvano disse QUE TRISTE e aceitou."},
    "ABBB": {"final": "STACK OVERFLOW: Assumiu o erro, voltou à árvore da aula e pesquisou 20x. Passou no sufoco."},
    "BAAA": {"final": "RETORNO DO HERÓI: Cochilou 15 min, codou e apresentou com voz de documentário. Turma amou."},
    "BAAB": {"final": "MILAGRE DO GITHUB: Notebook travou sem subir pra nuvem. Mostrou o link no celular e salvou."},
    "BABA": {"final": "SONO DA BELEZA: Dormiu no teclado, acordou com 'kkkkkk' no código. E RODOU mesmo assim."},
    "BABB": {"final": "APRESENTADOR FANTASMA: Entrou atrasado igual herói, capa voando (era a mochila). Deu tempo."},
    "BBAA": {"final": "MARATONISTA: Codou com spoiler e falou da série na apresentação. A turma riu, mas passou."},
    "BBAB": {"final": "ZAP DA SALVAÇÃO: Pediu ajuda de madrugada e a turma toda salvou. Virou festa do código."},
    "BBBA": {"final": "DEUS DO DEADLINE: Fez em 2h no dia 03/12 com café e pânico. Tirou mais que quem estudou."},
    "BBBB": {"final": "APOCALIPSE DO NULL: Sem código e sem GitHub. A Árvore disse 'QUI TRISTE'. Foi na imaginação."},
}

def limpar_tela():
    import os
    os.system("cls" if os.name == "nt" else "clear")

def jogar():
    caminho = ""
    while True:
        no = HISTORIA[caminho]
        limpar_tela()
        print("=" * 60)
        print("🌳  A ÁRVORE DO MAGO SILVANO  🧙")
        print("    Aula do Professor Malfatti - Apresentação 03/12")
        print("=" * 60)

        if "final" in no:
            print("\n✨ --- FINAL --- ✨")
            print(f"\n{no['final']}")
            print(f"\nSeu caminho: {' ➜ '.join(caminho)}  ({caminho})")
            de_novo = input("\nQuer jogar de novo? (S / N): ").strip().upper()
            if de_novo == "S":
                return jogar()
            print("\nObrigado por jogar! Que a Árvore esteja com você. 🌳")
            break

        passo = len(caminho) + 1
        print(f"\nPasso {passo} de 4  |  Caminho até aqui: {caminho or 'início'}")
        print(f"\n{no['texto']}")
        print(f"\n  [A] {no['A']}")
        print(f"  [B] {no['B']}")

        escolha = input("\nEscolha A ou B: ").strip().upper()
        if escolha not in ["A", "B"]:
            print("\n🌳 A Árvore gritou: SÓ TEM A E B, MEU FILHO!")
            input("Aperte ENTER para tentar de novo...")
            continue
        caminho += escolha

if __name__ == "__main__":
    jogar()
    
