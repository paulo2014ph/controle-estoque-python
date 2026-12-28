estoque = []
total_vendas = 0.0

while True:
    print("\n=== CONTROLE DE ESTOQUE E VENDAS ===")
    print("1 - Cadastrar produto")
    print("2 - Listar produtos")
    print("3 - Registrar venda")
    print("4 - Ver total vendido")
    print("5 - Sair")

    opcao = input("Escolha uma opção: ").strip()

    if opcao == "1":
        nome = input("Nome do produto: ").strip()
        preco = float(input("Preço unitário (R$): "))
        quantidade = int(input("Quantidade em estoque: "))

        produto = {
            "nome": nome,
            "preco": preco,
            "quantidade": quantidade
        }
        estoque.append(produto)
        print(f"Produto '{nome}' cadastrado com sucesso!")

    elif opcao == "2":
        if not estoque:
            print("Nenhum produto cadastrado no momento.")
        else:
            print("\n--- PRODUTOS EM ESTOQUE ---")
            for i, item in enumerate(estoque, start=1):
                print(f"{i}. {item['nome']} | Preço: R$ {item['preco']:.2f} | Qtd: {item['quantidade']}")

    elif opcao == "3":
        if not estoque:
            print("Cadastre um produto antes de registrar uma venda.")
        else:
            print("\n--- REGISTRAR VENDA ---")
            for i, item in enumerate(estoque, start=1):
                print(f"{i}. {item['nome']} (Disponível: {item['quantidade']})")

            escolha = int(input("Digite o número do produto vendido: ")) - 1

            if 0 <= escolha < len(estoque):
                produto_escolhido = estoque[escolha]
                qtd_venda = int(input(f"Quantidade vendida de '{produto_escolhido['nome']}': "))

                if qtd_venda <= 0:
                    print("Quantidade inválida.")
                elif qtd_venda > produto_escolhido["quantidade"]:
                    print("Estoque insuficiente para essa venda.")
                else:
                    produto_escolhido["quantidade"] -= qtd_venda
                    valor_venda = produto_escolhido["preco"] * qtd_venda
                    total_vendas += valor_venda
                    print(f"Venda registrada! Valor: R$ {valor_venda:.2f}")
            else:
                print("Produto não encontrado.")

    elif opcao == "4":
        print(f"\nTotal acumulado em vendas: R$ {total_vendas:.2f}")

    elif opcao == "5":
        print("Encerrando o sistema. Até logo!")
        break

    else:
        print("Opção inválida. Digite um número de 1 a 5.")
