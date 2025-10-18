# day11


import  random
cards = [11, 2, 3, 4, 5, 6, 7, 8, 9, 10, 10, 10, 10]

palyer =[]
game =0
pt = 0
pc = []
gamepc  = 0

# def summ (dem):
#     bat =0
#     for ch in dem:
#         # print (ch)
#         bat+=ch
#     print(bat)
# dem = [2,1,5]
# summ( dem)

ask = input("do you paly y n")
if ask == "y":
    for bum in range(2):
        cardp = random.choice( cards)
        palyer.append(cardp)
        pt = sum(palyer)
    print(palyer)
    # print(pt)
    #pc
    cardc = random.choice(cards)
    pc.append(cardc)
    print(f"pc{pc}")

    while game == 0:
        ask2 = input("do need another card y n")
        if ask2 == "y":
            cardp = random.choice(cards)
            palyer.append(cardp)
            print(palyer)
            pt = sum(palyer)
            # print(pt)
            if pt >= 21:
                print("you lost")
                print(f"pc{pc}")
                cards[0]=1
                print(pt)
                game =1

        if ask2 == "n":
            print(palyer)
            print(pt)
            game=1
            cardc = random.choice(cards)
            pc.append(cardc)
            gamepc = sum(pc)
            # print (gamepc)
            if gamepc >21:
                cards[0] = 1
            while gamepc < 17:
                if gamepc <= 17:
                    cardc = random.choice(cards)
                    pc.append(cardc)
                    gamepc = sum(pc)

            print(f"{pc}pc")
            print(gamepc)

            if gamepc > 21:
                cards[0] = 1
                print("u win")
            elif gamepc > pt:
                print("pc win")



            if gamepc == pt:
                print("drw")
            if gamepc < pt:
                print("yu win")





          





