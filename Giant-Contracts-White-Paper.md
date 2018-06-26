# Preface

Smart contracts are computer programs that automatically fulfill the terms of the contract which are fixed at the time of its creation. The concept of autonomous contracts is not new and it was first formulated in 1994 by a cryptographer Nick Szabo. However, due to the lack of a decentralized and at the same time secure environment, his idea has not been widely implemented. 

The first working example of such environment appeared in 2008 and it is known as Bitcoin. To verify and confirm Bitcoin transactions the Bitcoin blockchain uses a very simple virtual machine, the so-called Bitcoin Script. Bitcoin Script allows you to implement scenarios which are more complex than just transfer of funds, for instance, a receival of  payment by multi-signature, deferred payments and so on. However, Bitcoin Script cannot be described as a complete environment for smart contracts since such script is not a separate entity in the Bitcoin blockchain. Due to this fact, the more complex logic with an autonomous smart contract balance or with transfers from one smart contract to another cannot be implemented.

A fundamentally new blockchain - Ethereum was launched in 2014 and it provided a full-fledged environment for the execution of smart contracts. In comparison with the Bitcoin Script, the Ethereum virtual machine allows you to realize almost any idea in the form of a smart contract. Nevertheless, the implementation of Ethereum has several disadvantages such as: 

* The code of the smart contract, which is already in the blockchain, cannot be changed and this can create inconveniences for fixing bugs of smart contracts. Thus, the creation of a new code leads to a new smart contract deployment which leads to a new smart contract address. These steps cause both a change to the whole logic tied to the address of the previous version of the smart contract and a loss of confidential information stored in the contract repository. The majority of Ethereum smart contracts remain uncorrected, which makes the use of such smart contracts risky for ordinary users of the Ethereum network.
* A barrier for the entrance of new developers into the development of smart contracts because of the Ethereum's own programming language Solidity.

Implementation of the Giant smart contracts offers the following features:

* JavaScript of ECMAScript 6 standard - a programming language for writing the Giant smart contracts
* The possibility to edit the code of the deployed smart contract
* The signature of a smart contract with a private key of the Giant masternode for its deployment into the main Giant network

# Giant virtual machine

The Giant virtual machine executes JavaScript code of the ECMAScript 6 standard. Giant uses a specific JS engine V8 (Chrome) version 6.6. Thus, the programming language of the Giant smart contracts supports ECMAScript 6 features as much as the V8 does. It is important to note that in V8 the majority of the ES6 features are supported only when use strict is on.

A number of conditionalities are applied in the GiantContracts:

* Smart contract is a class declaration
* The class of a smart contract should be exported from the source code of a module by default, that is, by export default command
* The class of a smart contract should be inherited from the Contract class provided by the Giant
* All declared methods in the smart contract class are public and available for call in the blockchain
* All the declared methods and properties of the smart contract class are stored as part of the smart contract object in the smart contract storage
* The source code of a smart contract сan contain JS code outside the smart contract class, but the properties installed outside the class of the smart contract are not saved between the executions of the smart contract

Basic contract implies a number of certain conventions fixed in the form of a class. Each smart contract has an address, which means it can accept payments and has its own balance. The basic implementation of the Contract class will provide the basic capabilities of a smart contract both to accept transactions where the recipient is the current smart contract and to send transactions where the sender is the current smart contract.

Thus, the simplest Giant smart contract is as follows:

<pre>
‘use strict’
import Contract from ‘GiantContract’

export default class SimpleContract extends Contract {
  
  constructor(text = ‘Hello world!’) {
    this.text = text
  }
  
  setText(text) {
    this.text = text
  }

  getText() {
    return this.text
  }
}
</pre>

The implementation of the Giant smart contract execution environment will have some limitations in order to resolve non-deterministic behavior issues of JS code on different nodes. If the smart contract is not deterministic, the results of different nodes may be inconsistent. As a result, a consensus between nodes cannot be reached and the network becomes stagnant. These restrictions will be described in more detail in a GiantContracts technical documentation.

# Smart contract code updating

The smart contract code updating mechanism is a very demanded feature that is lacking in the ecosystem of Ethereum, Neo and in the other smart contracts. Smart contract code update will allow: 

* not to lose sensitive data of the smart contract, during its update
* to promptly fix bugs in a working smart contract
* to iteratively develop a smart contract, gradually improving its functionality

Javascript is a dynamic programming language that allows you to define data types and to perform syntax analysis and “just in time” compilation, at the stage of program execution. Each smart contract has its own isolated storage, which stores the status of the smart contract execution. It stores the status since the moment of its deployment into the blockchain and until the last call of any smart contract method. Because of the dynamic nature of the Javascript, the method declared in a smart contract class is also an object that is kept in the smart contract storage. This allows you to replace the smart contract method, through a special method provided by the developer of the smart contract.

An example of an implementation of such mechanism with a simple verification where changes to the smart contract code can be made by the same user who carried out the smart contract deployment, is given below:

<pre>
‘use strict’
import Contract from ‘GiantContract’
import {getCallerAddress} from ‘GiantBlockchain’

export default class ChangableContract extends Contract {
  
  constructor() {
    this.owner = getCallerAddress()
    this.a = 1
    this.b = 2
  }
  
  get() {
    return this.a
  }

  changeCode(newCode) {
    if (this.owner === getCallerAddress()) {
      eval(newCode)
    }
  }
}
</pre>

Example of execution in the js console:

<pre>
giantjs> const c = new ChangableContract()
giantjs> c.get()
1
giantjs> c.changeCode(‘this.get = () => this.b’)
giantjs> c.get()
2
</pre>

Even though, such mechanism is highly applicable for the developers of smart contracts, it could cause a potential vulnerability to smart contracts in cases when developer treats them dismissively. JS has built-in mechanisms for protection of the properties of the object from rewriting. In such case, the code of the smart contract will look as follows:

<pre>
…
export default class NotChangableContract extends Contract {
  …
}

Object.defineProperty(NotChangableContract.prototype, 'get', {
  value: () => this.a,
  enumerable: false,
  configurable: true,
  writable: false
});
</pre>

In this case, the progress in the JS shell will be as follows:

<pre>
giantjs> const c = new NotChangableContract()
giantjs> c.get()
1
giantjs> c.changeCode(‘this.get = () => this.b’)
giantjs> c.get()
1
</pre>

In the future, we are going to implement a support for the ES7 standard, which will have shorter solutions - decorators. With the help of the decorators, you can get the same solution in a more elegant way:

<pre>
…
function notModifyed(target, key, descriptor) {
    descriptor.writable = false;
    return descriptor;
}

export default class NotChangableContract extends Contract {
  …

  @notModifyed
  get() {
    return this.a
  }
}
</pre>

# Smart contracts interaction

In the Giant blockchain, smart contracts can interact with each other, in other words, some contracts can call the methods of other contracts or even generate new smart contracts. However, this kind of interaction has certain limitations, for instance, Giant will not support recursive calls of smart contracts. Recursion can be achieved within a contract, but it cannot cross the boundaries of the current contract.
The links between contracts can be both static and dynamic which gives greater flexibility to the interaction between smart contracts.

The static connection of the external smart contract will look like a simple import to the smart contract address, and then in the current smart contract it will be available as an object with methods available for calling, for example:

<pre>
‘use strict’
import Contract from ‘GiantContract’
import invokableContract from ‘0x123…’

export default class InvokedContract extends Contract {
  
  constructor() {
    this.foo = invokableContract.bar()
  }  
}
</pre>

Dynamic connection of an external smart contract is a more flexible solution and it is implemented through the call method imported from the GiantUtils package. It allows smart contracts to interact “just in time”. An example below demonstrates a simple interaction between two smart contracts where one smart contract can subscribe for a call of its methods with another smart contract.

The first smart contract has an interface for adding calls of other smart contracts:

<pre>
‘use strict’
import Contract from ‘GiantContract’
import {sha3, call, getTime} from 'GiantUtils'

export default class InvocationContract extends Contract {
  
  constructor() {
    this.invocations = new Map()
  }

  addInvocation(invokedAt, invokedContractId, fnName) {
    const invocationKey = sha3(invokedAt + invokedContractId + fnName)       
        
    this.invocations.set(invocationKey, {
      time: invokedAt,
      contractId: invokedContractId,
      fn: fnName
    }
  }
    
  getInvocations() {
    return this.invocations
  }
    
  invoke(invocationKey) {
    const invocation = this.invocations.get(invocationKey)
        
    if (invocation && invocation.invokedAt >= getTime()) {
      call(invocation.contractId, invocation.fnName)
      this.invocations.delete(invocationKey)
    }
  }
}
</pre>

The second smart contract signs to execute its method in the future in the constructor.

<pre>
‘use strict’
import Contract from ‘GiantContract’
import {getAddress, getBlockTime} from 'GiantBlockchain’
import invocationContract from ‘0x123…’

export default class InvokedInFutureContract extends Contract {
  
  constructor() {
    invocationContract.addInvocation(getBlockTime() + 3600, getAddress(), ‘foo’)
  }

  foo() {
    // doing something in future
  }
}
</pre>

This example has a number of disadvantages, for instance InvocationContract does not provide for the transfer of parameters into the called methods of other smart contracts. However, it is only a demonstration of the potential of the interaction of smart contracts in the Giant blockchain.

# Smart contracts destruction

Smart contracts destruction is an extremely useful feature for the Giant ecosystem. It will make impossible for users to utilise the outdated or irrelevant smart contracts and to clear all the data they use in the smart contract storage. Definitely, this mechanism should be used by the developers with caution. However, it is important to understand that all calls of the methods of the smart contract remain in the blockchain, therefore, the state of the storage of the smart contract until its destruction is completely recoverable. In fact, when a smart contract is destroyed, only the off-chain data of the smart contract is cleared.

Below you can see an example of a smart contract with a destroy function that is available to any user:

<pre>
‘use strict’
import Contract from ‘GiantContract’
import destroy from ‘GiantDestroy’

export default class DestroyableContract extends Contract {
  
  constructor() {
  }

  destroyContract() {
    destroy()
  }
}
</pre>

# Smart contracts signing

In the Giant’s mainnet a deploy and a call of the method of the smart contract  are possible only if it is signed by a private key of an active Giant’s masternode. This creates a barrier for a smart contract creation, but the use of this mechanism is due to several reasons:

* It does not allow the creation of garbage smart contracts in the Giant blockchain. Each smart contract should be useful and applicable for users of the Giant network
* The creator of the smart contract has to become an investor of the Giant network. It should encourage the growth of the audience interested in the development of the Giant blockchain
* The masternode owner has an opportunity to influence the development of the Giant technology through voting. In this case, the creators of smart contracts will have a real opportunity to influence the further development of the Giant smart contracts ecosystem

This restriction may be lifted in the future, but only if the Giant community vote so. 
In the testnet of Giant, the placement and the call of smart contract methods will not depend on the availability of an active masternode.

# Efficiency

The efficiency of execution of smart contracts is essential for the success of the ecosystem, as it directly affects the potential number of transactions per unit of time and increases or decreases the requirements for the hardware on which the full Giant network node is deployed. When we analyze the efficiency of any execution environment, there are two main metrics that are critical:

* The speed of code execution
* The speed of initialization of the execution environment

For smart contracts, the execution environment is often more important than the speed of the execution of instructions. Each time a smart contract is called, it must start a new virtual machine. Therefore, the speed of launching the virtual machine has a great impact on the efficiency of the smart contract system.
Giant uses the JS V8 engine as its smart contract execution environment, which  runs very quickly, takes up few resources and has built-in mechanisms for optimizing JS code.
V8 engine differs from the other JS engines by a high performance, and this has become more noticeable after the V8 switched to the use of Ignition + TurboFan.

# Fees

Unlike in Ethereum, Neo and other networks, where an additional token, the so-called GAS, is charged for the use of their ecosystem, we use a different approach to pay for the network resources in Giant. In the Giant network, the transaction fee does not go to the miner (the staker after the transition to POS in the future), but simply burns. The same happens when a smart contract is placed or its methods are executed. In doing so the user operates the price of the transaction in the smart contract (GasPrice analogue) and the amount that he can spend on the execution of the smart contract code. Means of deployment and call of smart contracts will assess the number of GIC tokens required for the execution of an operation. The unused commission will be burned.

The Giant architecture provides high redundancy of the storage capacity of the smart contract (essentially it is limited only by physically available space on the host), and the use of this capacity is not free. The deployment of a smart contract in the Giant network requires a fee, which will be determined further in the technical documentation. A smart contract deployed on the Giant blockchain can be used multiple times until it is destroyed by its creator.

Giant provides a secure execution environment for smart contracts. In order to execute the contract the consumption of computing resources for each full node in the network is required, so the users of smart contracts have to pay for the execution. If the commission is not enough to perform a smart contract then its execution will be interrupted and the commission will be burned.

The majority of simple smart contracts will be executed almost free of charge. More expensive will be the operations of deploying/updating the code of the smart contract in the blockchain, of calling other smart contracts and of using the storage of smart contracts.

# Examples of implementations of the smart contracts

All code samples are intended to demonstrate the ideas we want to implement and they cannot be taken as the final description of the syntax and vocabulary of the Giant smart contracts. Perhaps during the implementation, more appropriate technical solutions will be adopted.

Follow the documentation on our website and on our github account. We consider the code documentation as important as the code writing.

We want to make an open platform and we hope to attract a wide audience of developers, both for the development of smart contracts on the Giant blockchain, and for the participation in the development of the Giant itself.

## Locking smart contract

The contract implements a function that defines a specific time stamp. No one can withdraw any assets from the smart contract before the specified time expires. As soon as the specified time is reached, the owners of the contract can withdraw their assets.

The current time received under the contract is the time of the last block in the blockchain (the error is the average block time).

<pre>
‘use strict’
import Contract from ‘GiantContract’
import {GetBlockTime} from ‘GiantBlockchain’

export default class LockContract extends Contract {
  
  constructor(timestamp) {
    this.timestamp = timestamp
  }
  
  // overriding the method inherited from Contract class
  send(to, amount) {
    if (this.timestamp >= getBlockTime()) {
      super.send(to, amount)
    }
  }
}
</pre>

## Domain Name System smart contract

The contract introduced a system of domain names in which domain names point to data in the blockchain. These are not real Internet domain names. The above code implements requests, registration, transfer, and deletion of domain names.

<pre>
‘use strict’
import Contract from ‘GiantContract’
import {GetBlockTime, getCallerAddress} from ‘GiantBlockchain’

export default class DomainNameContract extends Contract {
  
  constructor() {
    this.domains = new Map()
  }

  query(domain) {
    return this.domains.get(domain)
  }

  register(domainName, ipv4) {
    if (this.domains.has(domainName)) {
      return false
    }

    this.domains.set(domainName, {
      owner: getCallerAddress(),
      address: ipv4
    })
    return true
  }

  transfer(domainName, ipv4) {
    const domain = this.domains.get(domainName)
    
    if (domain && domain.owner === getCallerAddress()) {
       domain.address = ipv4
    }
  }
  
  delete(domainName) {
    const domain = this.domains.get(domainName)
    
    if (domain && domain.owner === getCallerAddress()) {
       this.domains.delete(domain)
    }
  }
}
</pre>

## Token smart contract

The contract implements a simple logic of the token issued on the Giant blockchain. The smart contract provides for the preliminary release of 1,000,000 smart contract tokens and for the exchange of GIC tokens for smart contract tokens at the rate of 1:1.

<pre>
‘use strict’
import Contract from ‘GiantContract’
import {getAddress, getCallerAddress} from ‘GiantBlockchain’

export default class TokenContract extends Contract {
  
  constructor() {
    this.balances = new Map()
    this.balances.put(getAddress(), 1000000)
  }

  onTransaction(tx) {
    const contractAddress = getAddress()
    const contractBalance = this.balances.get(contractAddress)
    const recipientAddress = getCallerAddress()
    const recipientBalance = this.balances.get(recipientAddress)
    
    this.balances.set(contractAddress, contractBalance - tx.amount)
    this.balances.set(recipientAddress, 
      (recipientBalance ? recipientBalance : 0) + tx.amount)
  }

  getBalance(address) {
    return this.balances.get(address)
  }
}
</pre>

# Testing and debugging the smart contracts

Due to the low connectivity between the virtual machine and the blockchain, it is very easy to integrate Giant directly with any IDE to provide a test environment compatible with the execution environment of the Giant. Therefore, for the Giant smart contracts, it will be possible to easily write both modular and integration tests, using the popular testing frameworks of JS code.

# Summary

Bitcoin has created an era of blockchain and private decentralized money. Ethereum has created an era of smart contracts. Ethereum made a huge contribution to the idea, the economic model and the technological implementation of the smart contract system. Currently, the Ethereum platform has already implemented many distributed applications, such as gambling, digital assets, electronic gold, gaming platforms, various types of insurance which are already widely used in many industries. Theoretically, all these Dapps can be easily transferred to the Giant blockchain platform.

Giant does not just simply replicate the technological solutions of Ethereum or other networks, but offers new key features, namely:

* Development of smart contracts using JavaScript standard ES 6 (and ES7 in the near future)
* Smart contract code update
* Smart contracts destruction 




