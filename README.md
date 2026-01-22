# eth8
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract Faucet {
    function withdraw(uint256 amount) public {
        payable(msg.sender).transfer(amount);
    }

    receive() external payable {}
}
