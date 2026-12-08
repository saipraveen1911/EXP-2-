# Experiment 2: Blockchain-Based Crowdfunding (Kickstarter Alternative)
## Aim:
To create a decentralized crowdfunding platform where donors contribute funds only if the campaign goal is met.

## Algorithm:
A project owner starts a campaign with a funding goal and deadline.


Contributors can send ETH to the campaign.


If the goal is met before the deadline, funds are released to the project owner.


If the goal is not met, contributors can withdraw their funds.


## Program:
```
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract Crowdfunding {
    struct Campaign {
        address creator;
        uint256 goal;
        uint256 deadline;
        uint256 amountRaised;
        bool goalMet;
        mapping(address => uint256) contributions;
    }

    Campaign public campaign;

    constructor(uint256 _goal, uint256 _duration) {
        campaign.creator = msg.sender;
        campaign.goal = _goal;
        campaign.deadline = block.timestamp + _duration;
    }

    function contribute() public payable {
        require(block.timestamp < campaign.deadline, "Campaign ended");
        campaign.amountRaised += msg.value;
        campaign.contributions[msg.sender] += msg.value;
    }

    function withdrawFunds() public {
        require(msg.sender == campaign.creator, "Only creator can withdraw");
        require(campaign.amountRaised >= campaign.goal, "Goal not met");
        payable(msg.sender).transfer(campaign.amountRaised);
        campaign.goalMet = true;
    }

    function refund() public {
        require(block.timestamp > campaign.deadline, "Campaign still active");
        require(campaign.amountRaised < campaign.goal, "Goal was met");
        uint256 amount = campaign.contributions[msg.sender];
        campaign.contributions[msg.sender] = 0;
        payable(msg.sender).transfer(amount);
    }
}
```
# Expected Output:
Users can contribute ETH to the campaign.

<img width="1600" height="850" alt="WhatsApp Image 2026-12-03 at 12 38 52" src="https://github.com/user-attachments/assets/f6ba4e06-d441-4366-859f-bed796b78b17" />

If the goal is met, the creator can withdraw funds:

<img width="1600" height="850" alt="WhatsApp Image 2026-12-03 at 12 31 48" src="https://github.com/user-attachments/assets/07130d98-d6d2-4083-a12e-43314ffc4261" />

If the goal is not met, contributors can claim a refund:

<img width="1600" height="850" alt="WhatsApp Image 2026-12-03 at 12 28 15" src="https://github.com/user-attachments/assets/2c267ed9-695c-4864-8250-cac0b6026044" />

<img width="1600" height="850" alt="WhatsApp Image 2026-12-03 at 12 26 53" src="https://github.com/user-attachments/assets/e7696a14-0ced-426c-95e7-c3043d76ac11" />

# High-Level Overview:
Teaches decentralized fundraising.


Avoids fraud by ensuring funds are only transferred if the goal is met.


# RESULT: 

Successfully created a decentralized crowdfunding platform where donors contribute funds only if the campaign goal is met.
