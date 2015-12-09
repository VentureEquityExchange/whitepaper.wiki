**Functions of the GUI Development (GUI Features)**


`register : function(address, contractaddress, contenthash, next){`
        `var payload = {jsonrpc: '2.0',method: 'admin_register',params: [address, contractaddress, contenthash],id: 1};`
        `gethIPC(payload, function(data){`
            ``next(data.result);`
        `});    `
    `},`

Will register content hash to the codehash (hash of the code of the contract on contractaddress). The register transaction is sent from the address in the first parameter. The transaction needs to be processed and confirmed on the canonical chain for the registration to take effect. Register functions holds the contact address, contract address and hash.

 ``exportChain : function(file, next){``
        ``var payload = {jsonrpc: '2.0',method: 'admin_exportChain',params: [file],id: 1};``
        ``gethIPC(payload, function(data){``
            ``console.log(data);``
            ``next(data.result);``
        ``});``
    ``},``

Exports current Ethereum blockchain on the testnet or exports current Ethereum chain so that other users can import in the other blockchains or relatable chains.

    ``chainSyncStatus : function(next){``
        ``var payload = {jsonrpc: '2.0',method: 'admin_chainSyncStatus',params: [],id: 1};``
        ``gethIPC(payload, function(data){``
            ``next(data.result.blocksAvailable, data.result.blocksWaitingForImport, data.result.estimate,`` ``data.result.importing);``
        ``});``
    ``},``

Shows the synching of the chain status in relation to the client GUI of the ethereum network.


    ``verbosity : function(level, next){``
        ``var payload = {jsonrpc: '2.0',method: 'admin_verbosity',params: [level],id: 1};``
        ``gethIPC(payload, function(data){``
            ``next(data.result);``
        ``});``
    ``},``

Debugging option for the ethereum network. 0-6 (0=silent, 1=error, 2=warn, 3=info, 4=core, 5=debug, 6=debug detail)


    ``nodeInfo : function(next){``
        ``var payload = {jsonrpc: '2.0',method: 'admin_nodeInfo',params: [],id: 1};``
        ``gethIPC(payload, function(data){``
            ``next(data.result);``
        ``});``    `
    ``},``

Displays connected node information related to the node information on the Ethereum client.

    ``addPeer : function(nodeUrl, next){``
        ``var payload = {jsonrpc: '2.0',method: 'admin_addPeer',params: [nodeUrl],id: 1};``
        ``gethIPC(payload, function(data){``
            ``next(data.result);``
        ``});``
    ``},``

This allows people to add peers to the Ethereum node in case it doesn’t find any in the current geolocation.

    ``peers : function(next){``
        ``var payload = {jsonrpc: '2.0',method: 'admin_addPeer',params: [nodeUrl],id: 1};``
        ``gethIPC(payload, function(data){``
            ``next(data.result);``
        ``});``
    ``},``

Display peer lists for connected Ethereum nodes.

    ``startNatSpec : function(next){``
        ``var payload = {jsonrpc: '2.0',method: 'admin_startNatSpec',params: [],id: 1};``
        ``gethIPC(payload, function(data){``
            ``next(data.result);``
        ``});``    
    ``},``

Solidity contracts can have a special form of comments that form the basis of the Ethereum Natural Specification Format. Enables Natspec handshake confirmation.

When sending a transaction to a contract, Registry lookup and url fetching is used to retrieve authentic contract Info for it. It allows for prompting a user with authentic contract-specific confirmation messages.

   ``getContractInfo : function(address, next){``
        ``var payload = {jsonrpc: '2.0',method: 'admin_getContractInfo',params: [address],id: 1};``

This will retrieve the contract info (JSON) for a contract on the address

        ``gethIPC(payload, function(data){``
            ``next(data.result);``
        ``});``
    ``},``

Interprocess communication (IPC) is a set of programming interfaces that allow a programmer to coordinate activities among different program processes

    ``registerUrl : function(address, codehash, contenthash, next){``
        ``var payload = {jsonrpc: '2.0',method: 'admin_register',params: [address, codehash, contenthash],id: 1};``
        ``gethIPC(payload, function(data){``
            ``next(data.result);``
        ``});``
    ``}``
``};``

This will register a contant hash to the contract' codehash. This will be used to locate contract info json files. Address in the first parameter will be used to send the transaction.

``exports.Miner = {``
    ``start : function(threadCount, next){``
        ``var payload = {jsonrpc: '2.0',method: 'miner_start',params: [threadCount],id: 1};``
        ``gethIPC(payload, function(data){``
            ``next(data.result);``
        ``});``
    ``},``

Starts mining on with the given threadNumber of parallel threads. This is an optional argument. This starts mining on the ethereum client.

   ``stop : function(threadCount, next){``
        ``var payload = {jsonrpc: '2.0',method: 'miner_stop',params: [threadCount],id: 1};``
        ``gethIPC(payload, function(data){``
            ``next(data.result);``
        ``});``
    ``},``

Stops threadCount miners. This is an optional argument. This stops the mining function of the Ethereum client.

    ``startAutoDAG : function(next){``
        ``var payload = {jsonrpc: '2.0',method: 'miner_startAutoDAG',params: [],id: 1};``
         ``gethIPC(payload, function(data){``
             ``next(data.result);``
        ``});``
    ``},``

Starts automatic pregeneration of the ethashDAG. This process make sure that the DAG for the subsequent epoch is available allowing mining right after the new epoch starts. If this is used by most network nodes, then blocktimes are expected to be normal at epoch transition. Auto DAG is switched on automatically when mining is started and switched off when the miner stops.

  ``makeDAG : function(blockNumber, dir, next){``
        ``var payload = {jsonrpc: '2.0',method: 'miner_makeDAG',params: [blockNumber, dir],id: 1};``
        ``gethIPC(payload, function(data){``
            ``next(data.result);``
        ``});``
    ``},``

Generates the DAG for epoch blockNumber/epochLength. dir specifies a target directory, If dir is the empty string, then ethash will use the default directories ~/.ethash on Linux and MacOS, and ~\AppData\Ethash on Windows. The DAG file's name is full-<revision-number>R-<seedhash>


    ``hashrate : function(next){``
        ``var payload = {jsonrpc: '2.0',method: 'miner_hashrate',params: [],id: 1};``
        ``gethIPC(payload, function(data){``
            ``next(data.result);``
        ``});``
    ``},``

This shows the current mining hash rate of the ethereum network. This shows the culmination of the miner hash rate.


    ``setExtra : function(next){ // Set Extra Block data to include 'VΞX'``
        ``var payload = {jsonrpc: '2.0',method: 'miner_setExtra',params: ["VΞNTURΞ ΞQUITY ΞXCHANGΞ"],id: 1};``
        ``gethIPC(payload, function(data){``
            ``next(data.result);``
        ``});``    
    ``},``


Sets the extra data for the block when finding a block. Limited to 32 bytes.

   ``setGasPrice : function(gasPrice, next){``
        ``var payload = {jsonrpc: '2.0',method: 'miner_setGasPrice',params: [gasPrice],id: 1};``
        ``gethIPC(payload, function(data){``
            ``next(data.result);``
        ``});``
    ``},``

Sets the the gasprice for the miner.

    ``setEtherbase : function(account, next){``
        ``var payload = {jsonrpc: '2.0',method: 'miner_setEtherbase',params: [account],id: 1};``
        ``gethIPC(payload, function(data){``
            ``console.log(data);``
            ``next(data.result);``
        ``});``
    ``}``
``}``

Sets the the ether base, the address that will receive mining rewards.

``exports.Debug = {``
    ``setHead : function(blockNumber, next){``
        ``var payload = {jsonrpc: '2.0',method: 'debug_setHead',params: [blockNumber],id: 1};``
        ``gethIPC(payload, function(data){``
            ``next(data.result);``
        ``});``
    ``},``

Sets the current head of the blockchain to the block referred to by blockNumber.
Shows the debug log in the Ethereum gui client.

    ``seedHash : function(blockNumber, next){``
        ``var payload = {jsonrpc: '2.0',method: 'debug_seedHash',params: [blockNumber],id: 1};``
        ``gethIPC(payload, function(data){``
            ``next(data.result);``
        ``});``
    ``},``

Returns the hash for the epoch the given block is in. Selects seed hash on the which can be computed for each block by scanning through the block headers up until that point.


    ``processBlock : function(blockNumber, next){``
        ``var payload = {jsonrpc: '2.0',method: 'debug_processBlock',params: [blockNumber],id: 1};``
        ``gethIPC(payload, function(data){``
            ``next(data.result);``
        ``});``
    ``},``


   ``getBlockRlp : function(blockNumber, next){``
        ``var payload = {jsonrpc: '2.0',method: 'debug_getBlockRlp',params: [blockNumber],id: 1};``
        ``gethIPC(payload, function(data){``
            ``next(data.result);``
        ``});``
    ``},``

Processes the given block referred to by blockNumber with the VM in debug mode. Returns the hexadecimal representation of the RLP encoding of the block.

    ``printBlock : function(blockNumber, next){``
        ``var payload = {jsonrpc: '2.0',method: 'debug_printBlock',params: [blockNumber],id: 1};``
        ``gethIPC(payload, function(data){``
            ``next(data.result);``
        ``});``
    ``},``

Prints information about the block such as size, total difficulty, as well as header fields properly formatted.

    ``dumpBlock : function(blockNumber, next){``
        ``var payload = {jsonrpc: '2.0',method: 'debug_dumpBlock',params: [blockNumber],id: 1};``
        ``gethIPC(payload, function(data){``
            ``next(data.result);``
        });``
    },``

The raw dump of a block referred to by block number or block hash or undefined if the block is not found.

     ``metrics : function(raw, next){``
        ``var payload = {jsonrpc: '2.0',method: 'debug_metrics',params: [raw],id: 1};``
         ``gethIPC(payload, function(data){``
             ``next(data.result);``
        ``});``
    ``}``
``};``

Collection of metrics, and data analytics.


``exports.Personal = {``
    ``newAccount : function(next){``
        ``generatePassword(secret, salt, function(password){``
            ``var payload = {jsonrpc: '2.0',method: 'personal_newAccount',params: [password],id: 1};``
            ``gethIPC(payload, function(data){``
                ``next(data.result);``
            ``});``   
        ``});``
    ``},``

The personal api exposes method for personal the methods to manage, control or monitor your node.

``exports.loadScript = function(filePath, next){``
    ``var payload = {jsonrpc: '2.0',method: 'loadScript',params: [filePath],id: 1};``
    ``gethIPC(payload, function(data){``
        ``next(data.result);``
    ``});``
``};``

Loads a JavaScript file and executes it.

 ``exports.sleep = function(seconds, next){``
    ``var payload = {jsonrpc: '2.0',method: 'sleep',params: [seconds],id: 1};``
    ``gethIPC(payload, function(data){``
        next(data.result);``
    ``});``
``};``

 ``exports.Web3 = function(){``
    ``web3.setProvider(new web3.providers.IpcProvider(gethSocket, net));``
    ``return web3;``
 ``};``

The web3 exposes all methods of the JavaScript API.

      ``listAccounts : function(next){``
        ``var payload = {jsonrpc: '2.0',method: 'personal_listAccounts',params: [],id: 1};``
        ``gethIPC(payload, function(data){``
            ``next(data.result);``
        ``});``
    ``},``

Alllows the user to view the associated Ethereum accounts correlated with the Ethereum account.

    ``deleteAccount : function(address, password, next){``
        ``var payload = {jsonrpc: '2.0',method: 'personal_deleteAccount',params: [address, password],id: 1};``
        ``gethIPC(payload, function(data){``
            ``next(data.result);``
        ``});``
    ``},``

Allows the user to delete an associated Ethereum account.

    ``unlockAccount : function(address, next){``
        ``var duration = 120;``
        ``generatePassword(secret, salt, function(password){``
            ``var payload = {jsonrpc: '2.0',method: 'personal_unlockAccount',params: [address, password, duration],id: 1};``
            ``gethIPC(payload, function(data){``
                ``console.log(data);``
                ``next(data.result);``
            ``});`` 
        ``});``
    ``}``
``};``

This process unlocks the Ethereum account for the user, so when a user inputs a password the Ethereum password the account is unlocked and therefore usable.

 ``exports.TxPool = {``
    ``status : function(next){``
        ``var payload = {jsonrpc: '2.0',method: 'txpool_status',params: [],id: 1};``
        ``gethIPC(payload, function(data){``
            ``next(data.result.pending, data.result.queued);``
        ``});``
    ``}``
``};``

API that is offered in the Ethereum network this shows all transactions in the specified wallet. Number of pending/queued transactions.

 ``exports.Admin = {``
    ``datadir : function(next){``
         ``var payload = {jsonrpc: '2.0',method: 'admin_datadir',params: [],id: 1};``
        ``gethIPC(payload, function(data){``
            ``next(data.result);``
        ``});``
    ``},``


Export Admin API data.


