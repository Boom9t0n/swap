// SPDX-License-Identifier: MIT
pragma solidity ^0.8.0;

interface IUniswapV2Router {
    function swapExactETHForTokens(
        uint amountOutMin,
        address[] calldata path,
        address to,
        uint deadline
    ) external payable returns (uint[] memory amounts);
}

contract EthSwap {
    // Адрес роутера Uniswap V2 (на mainnet: 0x7a250d5630B4cF539739dF2C5dAcb4c659F2488D)
    IUniswapV2Router public uniswapRouter;
    
    constructor(address _uniswapRouter) {
        uniswapRouter = IUniswapV2Router(_uniswapRouter);
    }

    // Функция для свапа ETH на токен
    function swapEthForToken(
        address token, // Адрес токена, который хотим получить
        uint amountOutMin, // Минимальное количество токенов, которое хотим получить
        uint deadline // Крайний срок транзакции (время в секундах с эпохи Unix)
    ) external payable {
        // Проверяем, что отправлено ETH
        require(msg.value > 0, "Must send ETH to swap");

        // Путь обмена: [WETH, токен]
        address[] memory path = new address[](2);
        path[0] = uniswapRouter.WETH(); // WETH адрес
        path[1] = token;

        // Выполняем свап
        uniswapRouter.swapExactETHForTokens{value: msg.value}(
            amountOutMin,
            path,
            msg.sender, // Получатель токенов
            deadline
        );
    }

    // Функция для получения ETH, если контракт случайно получит их
    receive() external payable {}
}
