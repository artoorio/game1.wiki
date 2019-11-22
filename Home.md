Welcome to the game wiki!

Вот так можно проверить как работает код

    p1 = Player()
    p2 = Player()
    game = Game([p1,p2])
    for i in range(1,100):
        print('Game #',i, '. Starting stones is ', game.stones_on_table)
        game.play()
        game.give_rewards()
        for player in game.players:
            print(player.history)