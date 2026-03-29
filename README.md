# MessageBoard.sol
How to deploy a contract on Base Chain MessageBoard.sol
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract MessageBoard {
    string[] public messages;

    function postMessage(string memory _message) public {
        messages.push(_message);
    }

    function getMessageCount() public view returns (uint) {
        return messages.length;
    }
}
