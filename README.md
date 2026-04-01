# TicTacToe Test Task

## Минимальную uml диаграмму.

Диаграмма показывает основной модульный поток: host-сцена вызывает миниигру через `ITicTacToeMiniGameRunner`, runner загружает Addressable-prefab, внутри prefab запускается игровой цикл, после завершения наружу возвращается `TicTacToeMiniGameResult`.

```
flowchart LR
subgraph Host["Host Scene"]
Demo["TicTacToeDemoLauncher"]
RunnerApi["ITicTacToeMiniGameRunner"]
end

    subgraph Infra["Module Loading"]
        Runner["AddressableTicTacToeMiniGameRunner"]
        AssetConfig["TicTacToeMiniGameAssetConfig"]
    end

    subgraph Module["TicTacToe Mini Game Prefab"]
        Root["TicTacToeMiniGameRoot"]
        Presenter["TicTacToeBoardPresenter"]
        Session["TicTacToeMiniGameSession"]
        Result["TicTacToeMiniGameResult"]
        Reward["RewardData"]
    end

    Demo --> RunnerApi
    RunnerApi --> Runner
    Runner --> AssetConfig
    Runner --> Root
    Root --> Presenter
    Presenter --> Session
    Session --> Result
    Result --> Reward
    Runner --> Result
    Result --> Demo
```

