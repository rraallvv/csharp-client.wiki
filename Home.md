<a name='assembly'></a>
# NimiqClient

## Contents

- [Account](#T-Nimiq-Models-Account 'Nimiq.Models.Account')
  - [Address](#P-Nimiq-Models-Account-Address 'Nimiq.Models.Account.Address')
  - [Balance](#P-Nimiq-Models-Account-Balance 'Nimiq.Models.Account.Balance')
  - [Id](#P-Nimiq-Models-Account-Id 'Nimiq.Models.Account.Id')
  - [Type](#P-Nimiq-Models-Account-Type 'Nimiq.Models.Account.Type')
- [AccountType](#T-Nimiq-Models-AccountType 'Nimiq.Models.AccountType')
  - [basic](#F-Nimiq-Models-AccountType-basic 'Nimiq.Models.AccountType.basic')
  - [htlc](#F-Nimiq-Models-AccountType-htlc 'Nimiq.Models.AccountType.htlc')
  - [vesting](#F-Nimiq-Models-AccountType-vesting 'Nimiq.Models.AccountType.vesting')
- [Block](#T-Nimiq-Models-Block 'Nimiq.Models.Block')
  - [AccountsHash](#P-Nimiq-Models-Block-AccountsHash 'Nimiq.Models.Block.AccountsHash')
  - [BodyHash](#P-Nimiq-Models-Block-BodyHash 'Nimiq.Models.Block.BodyHash')
  - [Confirmations](#P-Nimiq-Models-Block-Confirmations 'Nimiq.Models.Block.Confirmations')
  - [Difficulty](#P-Nimiq-Models-Block-Difficulty 'Nimiq.Models.Block.Difficulty')
  - [ExtraData](#P-Nimiq-Models-Block-ExtraData 'Nimiq.Models.Block.ExtraData')
  - [Hash](#P-Nimiq-Models-Block-Hash 'Nimiq.Models.Block.Hash')
  - [Miner](#P-Nimiq-Models-Block-Miner 'Nimiq.Models.Block.Miner')
  - [MinerAddress](#P-Nimiq-Models-Block-MinerAddress 'Nimiq.Models.Block.MinerAddress')
  - [Nonce](#P-Nimiq-Models-Block-Nonce 'Nimiq.Models.Block.Nonce')
  - [Number](#P-Nimiq-Models-Block-Number 'Nimiq.Models.Block.Number')
  - [ParentHash](#P-Nimiq-Models-Block-ParentHash 'Nimiq.Models.Block.ParentHash')
  - [Pow](#P-Nimiq-Models-Block-Pow 'Nimiq.Models.Block.Pow')
  - [Size](#P-Nimiq-Models-Block-Size 'Nimiq.Models.Block.Size')
  - [Timestamp](#P-Nimiq-Models-Block-Timestamp 'Nimiq.Models.Block.Timestamp')
  - [Transactions](#P-Nimiq-Models-Block-Transactions 'Nimiq.Models.Block.Transactions')
- [BlockTemplate](#T-Nimiq-Models-BlockTemplate 'Nimiq.Models.BlockTemplate')
  - [Body](#P-Nimiq-Models-BlockTemplate-Body 'Nimiq.Models.BlockTemplate.Body')
  - [Header](#P-Nimiq-Models-BlockTemplate-Header 'Nimiq.Models.BlockTemplate.Header')
  - [Interlink](#P-Nimiq-Models-BlockTemplate-Interlink 'Nimiq.Models.BlockTemplate.Interlink')
  - [Target](#P-Nimiq-Models-BlockTemplate-Target 'Nimiq.Models.BlockTemplate.Target')
- [BlockTemplateBody](#T-Nimiq-Models-BlockTemplateBody 'Nimiq.Models.BlockTemplateBody')
  - [ExtraData](#P-Nimiq-Models-BlockTemplateBody-ExtraData 'Nimiq.Models.BlockTemplateBody.ExtraData')
  - [Hash](#P-Nimiq-Models-BlockTemplateBody-Hash 'Nimiq.Models.BlockTemplateBody.Hash')
  - [MerkleHashes](#P-Nimiq-Models-BlockTemplateBody-MerkleHashes 'Nimiq.Models.BlockTemplateBody.MerkleHashes')
  - [MinerAddr](#P-Nimiq-Models-BlockTemplateBody-MinerAddr 'Nimiq.Models.BlockTemplateBody.MinerAddr')
  - [PrunedAccounts](#P-Nimiq-Models-BlockTemplateBody-PrunedAccounts 'Nimiq.Models.BlockTemplateBody.PrunedAccounts')
  - [Transactions](#P-Nimiq-Models-BlockTemplateBody-Transactions 'Nimiq.Models.BlockTemplateBody.Transactions')
- [BlockTemplateHeader](#T-Nimiq-Models-BlockTemplateHeader 'Nimiq.Models.BlockTemplateHeader')
  - [AccountsHash](#P-Nimiq-Models-BlockTemplateHeader-AccountsHash 'Nimiq.Models.BlockTemplateHeader.AccountsHash')
  - [Height](#P-Nimiq-Models-BlockTemplateHeader-Height 'Nimiq.Models.BlockTemplateHeader.Height')
  - [InterlinkHash](#P-Nimiq-Models-BlockTemplateHeader-InterlinkHash 'Nimiq.Models.BlockTemplateHeader.InterlinkHash')
  - [NBits](#P-Nimiq-Models-BlockTemplateHeader-NBits 'Nimiq.Models.BlockTemplateHeader.NBits')
  - [PrevHash](#P-Nimiq-Models-BlockTemplateHeader-PrevHash 'Nimiq.Models.BlockTemplateHeader.PrevHash')
  - [Version](#P-Nimiq-Models-BlockTemplateHeader-Version 'Nimiq.Models.BlockTemplateHeader.Version')
- [Config](#T-Nimiq-Config 'Nimiq.Config')
  - [#ctor(scheme,user,password,host,port)](#M-Nimiq-Config-#ctor-System-String,System-String,System-String,System-String,System-Int64- 'Nimiq.Config.#ctor(System.String,System.String,System.String,System.String,System.Int64)')
  - [Host](#P-Nimiq-Config-Host 'Nimiq.Config.Host')
  - [Password](#P-Nimiq-Config-Password 'Nimiq.Config.Password')
  - [Port](#P-Nimiq-Config-Port 'Nimiq.Config.Port')
  - [Scheme](#P-Nimiq-Config-Scheme 'Nimiq.Config.Scheme')
  - [User](#P-Nimiq-Config-User 'Nimiq.Config.User')
- [ConsensusState](#T-Nimiq-Models-ConsensusState 'Nimiq.Models.ConsensusState')
  - [Connecting](#F-Nimiq-Models-ConsensusState-Connecting 'Nimiq.Models.ConsensusState.Connecting')
  - [Established](#F-Nimiq-Models-ConsensusState-Established 'Nimiq.Models.ConsensusState.Established')
  - [Syncing](#F-Nimiq-Models-ConsensusState-Syncing 'Nimiq.Models.ConsensusState.Syncing')
- [HTLC](#T-Nimiq-Models-HTLC 'Nimiq.Models.HTLC')
  - [HashAlgorithm](#P-Nimiq-Models-HTLC-HashAlgorithm 'Nimiq.Models.HTLC.HashAlgorithm')
  - [HashCount](#P-Nimiq-Models-HTLC-HashCount 'Nimiq.Models.HTLC.HashCount')
  - [HashRoot](#P-Nimiq-Models-HTLC-HashRoot 'Nimiq.Models.HTLC.HashRoot')
  - [Recipient](#P-Nimiq-Models-HTLC-Recipient 'Nimiq.Models.HTLC.Recipient')
  - [RecipientAddress](#P-Nimiq-Models-HTLC-RecipientAddress 'Nimiq.Models.HTLC.RecipientAddress')
  - [Sender](#P-Nimiq-Models-HTLC-Sender 'Nimiq.Models.HTLC.Sender')
  - [SenderAddress](#P-Nimiq-Models-HTLC-SenderAddress 'Nimiq.Models.HTLC.SenderAddress')
  - [Timeout](#P-Nimiq-Models-HTLC-Timeout 'Nimiq.Models.HTLC.Timeout')
  - [TotalAmount](#P-Nimiq-Models-HTLC-TotalAmount 'Nimiq.Models.HTLC.TotalAmount')
- [InternalErrorException](#T-Nimiq-InternalErrorException 'Nimiq.InternalErrorException')
  - [#ctor(message)](#M-Nimiq-InternalErrorException-#ctor-System-String- 'Nimiq.InternalErrorException.#ctor(System.String)')
- [JsonElementExtensions](#T-Nimiq-JsonElementExtensions 'Nimiq.JsonElementExtensions')
  - [GetObject()](#M-Nimiq-JsonElementExtensions-GetObject-System-Text-Json-JsonElement- 'Nimiq.JsonElementExtensions.GetObject(System.Text.Json.JsonElement)')
  - [GetObject\`\`1()](#M-Nimiq-JsonElementExtensions-GetObject``1-System-Text-Json-JsonElement- 'Nimiq.JsonElementExtensions.GetObject``1(System.Text.Json.JsonElement)')
- [LogLevel](#T-Nimiq-LogLevel 'Nimiq.LogLevel')
  - [Assert](#F-Nimiq-LogLevel-Assert 'Nimiq.LogLevel.Assert')
  - [Debug](#F-Nimiq-LogLevel-Debug 'Nimiq.LogLevel.Debug')
  - [Error](#F-Nimiq-LogLevel-Error 'Nimiq.LogLevel.Error')
  - [Info](#F-Nimiq-LogLevel-Info 'Nimiq.LogLevel.Info')
  - [Trace](#F-Nimiq-LogLevel-Trace 'Nimiq.LogLevel.Trace')
  - [Verbose](#F-Nimiq-LogLevel-Verbose 'Nimiq.LogLevel.Verbose')
  - [Warn](#F-Nimiq-LogLevel-Warn 'Nimiq.LogLevel.Warn')
- [MempoolInfo](#T-Nimiq-Models-MempoolInfo 'Nimiq.Models.MempoolInfo')
  - [Buckets](#P-Nimiq-Models-MempoolInfo-Buckets 'Nimiq.Models.MempoolInfo.Buckets')
  - [Total](#P-Nimiq-Models-MempoolInfo-Total 'Nimiq.Models.MempoolInfo.Total')
  - [TransactionsPerBucket](#P-Nimiq-Models-MempoolInfo-TransactionsPerBucket 'Nimiq.Models.MempoolInfo.TransactionsPerBucket')
- [NimiqClient](#T-Nimiq-NimiqClient 'Nimiq.NimiqClient')
  - [#ctor(config)](#M-Nimiq-NimiqClient-#ctor-Nimiq-Config- 'Nimiq.NimiqClient.#ctor(Nimiq.Config)')
  - [#ctor(scheme,user,password,host,port,client)](#M-Nimiq-NimiqClient-#ctor-System-String,System-String,System-String,System-String,System-Int64,System-Net-Http-HttpClient- 'Nimiq.NimiqClient.#ctor(System.String,System.String,System.String,System.String,System.Int64,System.Net.Http.HttpClient)')
  - [Auth](#P-Nimiq-NimiqClient-Auth 'Nimiq.NimiqClient.Auth')
  - [Client](#P-Nimiq-NimiqClient-Client 'Nimiq.NimiqClient.Client')
  - [Id](#P-Nimiq-NimiqClient-Id 'Nimiq.NimiqClient.Id')
  - [Url](#P-Nimiq-NimiqClient-Url 'Nimiq.NimiqClient.Url')
  - [Accounts()](#M-Nimiq-NimiqClient-Accounts 'Nimiq.NimiqClient.Accounts')
  - [BlockNumber()](#M-Nimiq-NimiqClient-BlockNumber 'Nimiq.NimiqClient.BlockNumber')
  - [Call\`\`1(method,parameters)](#M-Nimiq-NimiqClient-Call``1-System-String,System-Object[]- 'Nimiq.NimiqClient.Call``1(System.String,System.Object[])')
  - [Consensus()](#M-Nimiq-NimiqClient-Consensus 'Nimiq.NimiqClient.Consensus')
  - [Constant(constant,value)](#M-Nimiq-NimiqClient-Constant-System-String,System-Nullable{System-Int64}- 'Nimiq.NimiqClient.Constant(System.String,System.Nullable{System.Int64})')
  - [CreateAccount()](#M-Nimiq-NimiqClient-CreateAccount 'Nimiq.NimiqClient.CreateAccount')
  - [CreateRawTransaction(transaction)](#M-Nimiq-NimiqClient-CreateRawTransaction-Nimiq-Models-OutgoingTransaction- 'Nimiq.NimiqClient.CreateRawTransaction(Nimiq.Models.OutgoingTransaction)')
  - [GetAccount(address)](#M-Nimiq-NimiqClient-GetAccount-System-String- 'Nimiq.NimiqClient.GetAccount(System.String)')
  - [GetBalance(address)](#M-Nimiq-NimiqClient-GetBalance-System-String- 'Nimiq.NimiqClient.GetBalance(System.String)')
  - [GetBlockByHash(hash,fullTransactions)](#M-Nimiq-NimiqClient-GetBlockByHash-System-String,System-Nullable{System-Boolean}- 'Nimiq.NimiqClient.GetBlockByHash(System.String,System.Nullable{System.Boolean})')
  - [GetBlockByNumber(height,fullTransactions)](#M-Nimiq-NimiqClient-GetBlockByNumber-System-Int32,System-Nullable{System-Boolean}- 'Nimiq.NimiqClient.GetBlockByNumber(System.Int32,System.Nullable{System.Boolean})')
  - [GetBlockTemplate(address,extraData)](#M-Nimiq-NimiqClient-GetBlockTemplate-System-String,System-String- 'Nimiq.NimiqClient.GetBlockTemplate(System.String,System.String)')
  - [GetBlockTransactionCountByHash(hash)](#M-Nimiq-NimiqClient-GetBlockTransactionCountByHash-System-String- 'Nimiq.NimiqClient.GetBlockTransactionCountByHash(System.String)')
  - [GetBlockTransactionCountByNumber(height)](#M-Nimiq-NimiqClient-GetBlockTransactionCountByNumber-System-Int64- 'Nimiq.NimiqClient.GetBlockTransactionCountByNumber(System.Int64)')
  - [GetRawTransactionInfo(transaction)](#M-Nimiq-NimiqClient-GetRawTransactionInfo-System-String- 'Nimiq.NimiqClient.GetRawTransactionInfo(System.String)')
  - [GetTransactionByBlockHashAndIndex(hash,index)](#M-Nimiq-NimiqClient-GetTransactionByBlockHashAndIndex-System-String,System-Int64- 'Nimiq.NimiqClient.GetTransactionByBlockHashAndIndex(System.String,System.Int64)')
  - [GetTransactionByBlockNumberAndIndex(height,index)](#M-Nimiq-NimiqClient-GetTransactionByBlockNumberAndIndex-System-Int64,System-Int64- 'Nimiq.NimiqClient.GetTransactionByBlockNumberAndIndex(System.Int64,System.Int64)')
  - [GetTransactionByHash(hash)](#M-Nimiq-NimiqClient-GetTransactionByHash-System-String- 'Nimiq.NimiqClient.GetTransactionByHash(System.String)')
  - [GetTransactionReceipt(hash)](#M-Nimiq-NimiqClient-GetTransactionReceipt-System-String- 'Nimiq.NimiqClient.GetTransactionReceipt(System.String)')
  - [GetTransactionsByAddress(address,numberOfTransactions)](#M-Nimiq-NimiqClient-GetTransactionsByAddress-System-String,System-Nullable{System-Int64}- 'Nimiq.NimiqClient.GetTransactionsByAddress(System.String,System.Nullable{System.Int64})')
  - [GetWork(address,extraData)](#M-Nimiq-NimiqClient-GetWork-System-String,System-String- 'Nimiq.NimiqClient.GetWork(System.String,System.String)')
  - [Hashrate()](#M-Nimiq-NimiqClient-Hashrate 'Nimiq.NimiqClient.Hashrate')
  - [Init(scheme,user,password,host,port,client)](#M-Nimiq-NimiqClient-Init-System-String,System-String,System-String,System-String,System-Int64,System-Net-Http-HttpClient- 'Nimiq.NimiqClient.Init(System.String,System.String,System.String,System.String,System.Int64,System.Net.Http.HttpClient)')
  - [Log(tag,level)](#M-Nimiq-NimiqClient-Log-System-String,Nimiq-LogLevel- 'Nimiq.NimiqClient.Log(System.String,Nimiq.LogLevel)')
  - [Mempool()](#M-Nimiq-NimiqClient-Mempool 'Nimiq.NimiqClient.Mempool')
  - [MempoolContent(fullTransactions)](#M-Nimiq-NimiqClient-MempoolContent-System-Nullable{System-Boolean}- 'Nimiq.NimiqClient.MempoolContent(System.Nullable{System.Boolean})')
  - [MinFeePerByte(fee)](#M-Nimiq-NimiqClient-MinFeePerByte-System-Nullable{System-Int32}- 'Nimiq.NimiqClient.MinFeePerByte(System.Nullable{System.Int32})')
  - [MinerAddress()](#M-Nimiq-NimiqClient-MinerAddress 'Nimiq.NimiqClient.MinerAddress')
  - [MinerThreads(threads)](#M-Nimiq-NimiqClient-MinerThreads-System-Nullable{System-Int64}- 'Nimiq.NimiqClient.MinerThreads(System.Nullable{System.Int64})')
  - [Mining(state)](#M-Nimiq-NimiqClient-Mining-System-Nullable{System-Boolean}- 'Nimiq.NimiqClient.Mining(System.Nullable{System.Boolean})')
  - [PeerCount()](#M-Nimiq-NimiqClient-PeerCount 'Nimiq.NimiqClient.PeerCount')
  - [PeerList()](#M-Nimiq-NimiqClient-PeerList 'Nimiq.NimiqClient.PeerList')
  - [PeerState(address,command)](#M-Nimiq-NimiqClient-PeerState-System-String,Nimiq-Models-PeerStateCommand- 'Nimiq.NimiqClient.PeerState(System.String,Nimiq.Models.PeerStateCommand)')
  - [Pool(address)](#M-Nimiq-NimiqClient-Pool-System-Object- 'Nimiq.NimiqClient.Pool(System.Object)')
  - [PoolConfirmedBalance()](#M-Nimiq-NimiqClient-PoolConfirmedBalance 'Nimiq.NimiqClient.PoolConfirmedBalance')
  - [PoolConnectionState()](#M-Nimiq-NimiqClient-PoolConnectionState 'Nimiq.NimiqClient.PoolConnectionState')
  - [ResetConstant(constant)](#M-Nimiq-NimiqClient-ResetConstant-System-String- 'Nimiq.NimiqClient.ResetConstant(System.String)')
  - [SendRawTransaction(transaction)](#M-Nimiq-NimiqClient-SendRawTransaction-System-String- 'Nimiq.NimiqClient.SendRawTransaction(System.String)')
  - [SendTransaction(transaction)](#M-Nimiq-NimiqClient-SendTransaction-Nimiq-Models-OutgoingTransaction- 'Nimiq.NimiqClient.SendTransaction(Nimiq.Models.OutgoingTransaction)')
  - [SubmitBlock(block)](#M-Nimiq-NimiqClient-SubmitBlock-System-String- 'Nimiq.NimiqClient.SubmitBlock(System.String)')
  - [Syncing()](#M-Nimiq-NimiqClient-Syncing 'Nimiq.NimiqClient.Syncing')
- [OutgoingTransaction](#T-Nimiq-Models-OutgoingTransaction 'Nimiq.Models.OutgoingTransaction')
  - [Data](#P-Nimiq-Models-OutgoingTransaction-Data 'Nimiq.Models.OutgoingTransaction.Data')
  - [Fee](#P-Nimiq-Models-OutgoingTransaction-Fee 'Nimiq.Models.OutgoingTransaction.Fee')
  - [From](#P-Nimiq-Models-OutgoingTransaction-From 'Nimiq.Models.OutgoingTransaction.From')
  - [FromType](#P-Nimiq-Models-OutgoingTransaction-FromType 'Nimiq.Models.OutgoingTransaction.FromType')
  - [To](#P-Nimiq-Models-OutgoingTransaction-To 'Nimiq.Models.OutgoingTransaction.To')
  - [ToType](#P-Nimiq-Models-OutgoingTransaction-ToType 'Nimiq.Models.OutgoingTransaction.ToType')
  - [Value](#P-Nimiq-Models-OutgoingTransaction-Value 'Nimiq.Models.OutgoingTransaction.Value')
- [Peer](#T-Nimiq-Models-Peer 'Nimiq.Models.Peer')
  - [Address](#P-Nimiq-Models-Peer-Address 'Nimiq.Models.Peer.Address')
  - [AddressState](#P-Nimiq-Models-Peer-AddressState 'Nimiq.Models.Peer.AddressState')
  - [ConnectionState](#P-Nimiq-Models-Peer-ConnectionState 'Nimiq.Models.Peer.ConnectionState')
  - [HeadHash](#P-Nimiq-Models-Peer-HeadHash 'Nimiq.Models.Peer.HeadHash')
  - [Id](#P-Nimiq-Models-Peer-Id 'Nimiq.Models.Peer.Id')
  - [Latency](#P-Nimiq-Models-Peer-Latency 'Nimiq.Models.Peer.Latency')
  - [Rx](#P-Nimiq-Models-Peer-Rx 'Nimiq.Models.Peer.Rx')
  - [TimeOffset](#P-Nimiq-Models-Peer-TimeOffset 'Nimiq.Models.Peer.TimeOffset')
  - [Tx](#P-Nimiq-Models-Peer-Tx 'Nimiq.Models.Peer.Tx')
  - [Version](#P-Nimiq-Models-Peer-Version 'Nimiq.Models.Peer.Version')
- [PeerAddressState](#T-Nimiq-Models-PeerAddressState 'Nimiq.Models.PeerAddressState')
  - [banned](#F-Nimiq-Models-PeerAddressState-banned 'Nimiq.Models.PeerAddressState.banned')
  - [established](#F-Nimiq-Models-PeerAddressState-established 'Nimiq.Models.PeerAddressState.established')
  - [failed](#F-Nimiq-Models-PeerAddressState-failed 'Nimiq.Models.PeerAddressState.failed')
  - [new](#F-Nimiq-Models-PeerAddressState-new 'Nimiq.Models.PeerAddressState.new')
  - [tried](#F-Nimiq-Models-PeerAddressState-tried 'Nimiq.Models.PeerAddressState.tried')
- [PeerConnectionState](#T-Nimiq-Models-PeerConnectionState 'Nimiq.Models.PeerConnectionState')
  - [closed](#F-Nimiq-Models-PeerConnectionState-closed 'Nimiq.Models.PeerConnectionState.closed')
  - [connected](#F-Nimiq-Models-PeerConnectionState-connected 'Nimiq.Models.PeerConnectionState.connected')
  - [connecting](#F-Nimiq-Models-PeerConnectionState-connecting 'Nimiq.Models.PeerConnectionState.connecting')
  - [established](#F-Nimiq-Models-PeerConnectionState-established 'Nimiq.Models.PeerConnectionState.established')
  - [negotiating](#F-Nimiq-Models-PeerConnectionState-negotiating 'Nimiq.Models.PeerConnectionState.negotiating')
  - [new](#F-Nimiq-Models-PeerConnectionState-new 'Nimiq.Models.PeerConnectionState.new')
- [PeerStateCommand](#T-Nimiq-Models-PeerStateCommand 'Nimiq.Models.PeerStateCommand')
  - [Ban](#F-Nimiq-Models-PeerStateCommand-Ban 'Nimiq.Models.PeerStateCommand.Ban')
  - [Connect](#F-Nimiq-Models-PeerStateCommand-Connect 'Nimiq.Models.PeerStateCommand.Connect')
  - [Disconnect](#F-Nimiq-Models-PeerStateCommand-Disconnect 'Nimiq.Models.PeerStateCommand.Disconnect')
  - [Unban](#F-Nimiq-Models-PeerStateCommand-Unban 'Nimiq.Models.PeerStateCommand.Unban')
- [PoolConnectionState](#T-Nimiq-Models-PoolConnectionState 'Nimiq.Models.PoolConnectionState')
  - [closed](#F-Nimiq-Models-PoolConnectionState-closed 'Nimiq.Models.PoolConnectionState.closed')
  - [connected](#F-Nimiq-Models-PoolConnectionState-connected 'Nimiq.Models.PoolConnectionState.connected')
  - [connecting](#F-Nimiq-Models-PoolConnectionState-connecting 'Nimiq.Models.PoolConnectionState.connecting')
- [RawAccount](#T-Nimiq-NimiqClient-RawAccount 'Nimiq.NimiqClient.RawAccount')
- [RemoteErrorException](#T-Nimiq-RemoteErrorException 'Nimiq.RemoteErrorException')
  - [#ctor(message)](#M-Nimiq-RemoteErrorException-#ctor-System-String- 'Nimiq.RemoteErrorException.#ctor(System.String)')
- [ResponseError](#T-Nimiq-ResponseError 'Nimiq.ResponseError')
  - [Code](#P-Nimiq-ResponseError-Code 'Nimiq.ResponseError.Code')
  - [Message](#P-Nimiq-ResponseError-Message 'Nimiq.ResponseError.Message')
- [Root\`1](#T-Nimiq-NimiqClient-Root`1 'Nimiq.NimiqClient.Root`1')
- [StringEnumeration](#T-Nimiq-StringEnumeration 'Nimiq.StringEnumeration')
  - [#ctor(value)](#M-Nimiq-StringEnumeration-#ctor-System-String- 'Nimiq.StringEnumeration.#ctor(System.String)')
  - [Value](#P-Nimiq-StringEnumeration-Value 'Nimiq.StringEnumeration.Value')
  - [Equals(obj)](#M-Nimiq-StringEnumeration-Equals-System-Object- 'Nimiq.StringEnumeration.Equals(System.Object)')
  - [GetHashCode()](#M-Nimiq-StringEnumeration-GetHashCode 'Nimiq.StringEnumeration.GetHashCode')
  - [ToString()](#M-Nimiq-StringEnumeration-ToString 'Nimiq.StringEnumeration.ToString')
  - [op_Equality(a,b)](#M-Nimiq-StringEnumeration-op_Equality-Nimiq-StringEnumeration,System-Object- 'Nimiq.StringEnumeration.op_Equality(Nimiq.StringEnumeration,System.Object)')
  - [op_Implicit(obj)](#M-Nimiq-StringEnumeration-op_Implicit-Nimiq-StringEnumeration-~System-String 'Nimiq.StringEnumeration.op_Implicit(Nimiq.StringEnumeration)~System.String')
  - [op_Inequality(a,b)](#M-Nimiq-StringEnumeration-op_Inequality-Nimiq-StringEnumeration,System-Object- 'Nimiq.StringEnumeration.op_Inequality(Nimiq.StringEnumeration,System.Object)')
- [SyncStatus](#T-Nimiq-Models-SyncStatus 'Nimiq.Models.SyncStatus')
  - [CurrentBlock](#P-Nimiq-Models-SyncStatus-CurrentBlock 'Nimiq.Models.SyncStatus.CurrentBlock')
  - [HighestBlock](#P-Nimiq-Models-SyncStatus-HighestBlock 'Nimiq.Models.SyncStatus.HighestBlock')
  - [StartingBlock](#P-Nimiq-Models-SyncStatus-StartingBlock 'Nimiq.Models.SyncStatus.StartingBlock')
- [Transaction](#T-Nimiq-Models-Transaction 'Nimiq.Models.Transaction')
  - [BlockHash](#P-Nimiq-Models-Transaction-BlockHash 'Nimiq.Models.Transaction.BlockHash')
  - [BlockNumber](#P-Nimiq-Models-Transaction-BlockNumber 'Nimiq.Models.Transaction.BlockNumber')
  - [Confirmations](#P-Nimiq-Models-Transaction-Confirmations 'Nimiq.Models.Transaction.Confirmations')
  - [Data](#P-Nimiq-Models-Transaction-Data 'Nimiq.Models.Transaction.Data')
  - [Fee](#P-Nimiq-Models-Transaction-Fee 'Nimiq.Models.Transaction.Fee')
  - [Flags](#P-Nimiq-Models-Transaction-Flags 'Nimiq.Models.Transaction.Flags')
  - [From](#P-Nimiq-Models-Transaction-From 'Nimiq.Models.Transaction.From')
  - [FromAddress](#P-Nimiq-Models-Transaction-FromAddress 'Nimiq.Models.Transaction.FromAddress')
  - [Hash](#P-Nimiq-Models-Transaction-Hash 'Nimiq.Models.Transaction.Hash')
  - [Timestamp](#P-Nimiq-Models-Transaction-Timestamp 'Nimiq.Models.Transaction.Timestamp')
  - [To](#P-Nimiq-Models-Transaction-To 'Nimiq.Models.Transaction.To')
  - [ToAddress](#P-Nimiq-Models-Transaction-ToAddress 'Nimiq.Models.Transaction.ToAddress')
  - [TransactionIndex](#P-Nimiq-Models-Transaction-TransactionIndex 'Nimiq.Models.Transaction.TransactionIndex')
  - [Value](#P-Nimiq-Models-Transaction-Value 'Nimiq.Models.Transaction.Value')
- [TransactionReceipt](#T-Nimiq-Models-TransactionReceipt 'Nimiq.Models.TransactionReceipt')
  - [BlockHash](#P-Nimiq-Models-TransactionReceipt-BlockHash 'Nimiq.Models.TransactionReceipt.BlockHash')
  - [BlockNumber](#P-Nimiq-Models-TransactionReceipt-BlockNumber 'Nimiq.Models.TransactionReceipt.BlockNumber')
  - [Confirmations](#P-Nimiq-Models-TransactionReceipt-Confirmations 'Nimiq.Models.TransactionReceipt.Confirmations')
  - [Timestamp](#P-Nimiq-Models-TransactionReceipt-Timestamp 'Nimiq.Models.TransactionReceipt.Timestamp')
  - [TransactionHash](#P-Nimiq-Models-TransactionReceipt-TransactionHash 'Nimiq.Models.TransactionReceipt.TransactionHash')
  - [TransactionIndex](#P-Nimiq-Models-TransactionReceipt-TransactionIndex 'Nimiq.Models.TransactionReceipt.TransactionIndex')
- [VestingContract](#T-Nimiq-Models-VestingContract 'Nimiq.Models.VestingContract')
  - [Owner](#P-Nimiq-Models-VestingContract-Owner 'Nimiq.Models.VestingContract.Owner')
  - [OwnerAddress](#P-Nimiq-Models-VestingContract-OwnerAddress 'Nimiq.Models.VestingContract.OwnerAddress')
  - [VestingStart](#P-Nimiq-Models-VestingContract-VestingStart 'Nimiq.Models.VestingContract.VestingStart')
  - [VestingStepAmount](#P-Nimiq-Models-VestingContract-VestingStepAmount 'Nimiq.Models.VestingContract.VestingStepAmount')
  - [VestingStepBlocks](#P-Nimiq-Models-VestingContract-VestingStepBlocks 'Nimiq.Models.VestingContract.VestingStepBlocks')
  - [VestingTotalAmount](#P-Nimiq-Models-VestingContract-VestingTotalAmount 'Nimiq.Models.VestingContract.VestingTotalAmount')
- [Wallet](#T-Nimiq-Models-Wallet 'Nimiq.Models.Wallet')
  - [Address](#P-Nimiq-Models-Wallet-Address 'Nimiq.Models.Wallet.Address')
  - [Id](#P-Nimiq-Models-Wallet-Id 'Nimiq.Models.Wallet.Id')
  - [PrivateKey](#P-Nimiq-Models-Wallet-PrivateKey 'Nimiq.Models.Wallet.PrivateKey')
  - [PublicKey](#P-Nimiq-Models-Wallet-PublicKey 'Nimiq.Models.Wallet.PublicKey')
- [WorkInstructions](#T-Nimiq-Models-WorkInstructions 'Nimiq.Models.WorkInstructions')
  - [Algorithm](#P-Nimiq-Models-WorkInstructions-Algorithm 'Nimiq.Models.WorkInstructions.Algorithm')
  - [Data](#P-Nimiq-Models-WorkInstructions-Data 'Nimiq.Models.WorkInstructions.Data')
  - [Suffix](#P-Nimiq-Models-WorkInstructions-Suffix 'Nimiq.Models.WorkInstructions.Suffix')
  - [Target](#P-Nimiq-Models-WorkInstructions-Target 'Nimiq.Models.WorkInstructions.Target')

<a name='T-Nimiq-Models-Account'></a>
## Account `type`

##### Namespace

Nimiq.Models

##### Summary

Normal Nimiq account object returned by the server.

<a name='P-Nimiq-Models-Account-Address'></a>
### Address `property`

##### Summary

User friendly address (NQ-address).

<a name='P-Nimiq-Models-Account-Balance'></a>
### Balance `property`

##### Summary

Balance of the account (in smallest unit).

<a name='P-Nimiq-Models-Account-Id'></a>
### Id `property`

##### Summary

Hex-encoded 20 byte address.

<a name='P-Nimiq-Models-Account-Type'></a>
### Type `property`

##### Summary

The account type associated with the account.

<a name='T-Nimiq-Models-AccountType'></a>
## AccountType `type`

##### Namespace

Nimiq.Models

##### Summary

Type of a Nimiq account.

<a name='F-Nimiq-Models-AccountType-basic'></a>
### basic `constants`

##### Summary

Normal Nimiq account.

<a name='F-Nimiq-Models-AccountType-htlc'></a>
### htlc `constants`

##### Summary

Hashed Timelock Contract.

<a name='F-Nimiq-Models-AccountType-vesting'></a>
### vesting `constants`

##### Summary

Vesting contract.

<a name='T-Nimiq-Models-Block'></a>
## Block `type`

##### Namespace

Nimiq.Models

##### Summary

Block returned by the server.

<a name='P-Nimiq-Models-Block-AccountsHash'></a>
### AccountsHash `property`

##### Summary

Hex-encoded 32-byte hash of the accounts tree root.

<a name='P-Nimiq-Models-Block-BodyHash'></a>
### BodyHash `property`

##### Summary

Hex-encoded 32-byte hash of the block body Merkle root.

<a name='P-Nimiq-Models-Block-Confirmations'></a>
### Confirmations `property`

##### Summary

Number of confirmations for this transaction (number of blocks on top of the block where this transaction was in).

<a name='P-Nimiq-Models-Block-Difficulty'></a>
### Difficulty `property`

##### Summary

Block difficulty, encoded as decimal number in string.

<a name='P-Nimiq-Models-Block-ExtraData'></a>
### ExtraData `property`

##### Summary

Hex-encoded value of the extra data field, maximum of 255 bytes.

<a name='P-Nimiq-Models-Block-Hash'></a>
### Hash `property`

##### Summary

Hex-encoded 32-byte hash of the block.

<a name='P-Nimiq-Models-Block-Miner'></a>
### Miner `property`

##### Summary

Hex-encoded 20 byte address of the miner of the block.

<a name='P-Nimiq-Models-Block-MinerAddress'></a>
### MinerAddress `property`

##### Summary

User friendly address (NQ-address) of the miner of the block.

<a name='P-Nimiq-Models-Block-Nonce'></a>
### Nonce `property`

##### Summary

The nonce of the block used to fulfill the Proof-of-Work.

<a name='P-Nimiq-Models-Block-Number'></a>
### Number `property`

##### Summary

Height of the block.

<a name='P-Nimiq-Models-Block-ParentHash'></a>
### ParentHash `property`

##### Summary

Hex-encoded 32-byte hash of the predecessor block.

<a name='P-Nimiq-Models-Block-Pow'></a>
### Pow `property`

##### Summary

Hex-encoded 32-byte Proof-of-Work hash of the block.

<a name='P-Nimiq-Models-Block-Size'></a>
### Size `property`

##### Summary

Block size in byte.

<a name='P-Nimiq-Models-Block-Timestamp'></a>
### Timestamp `property`

##### Summary

UNIX timestamp of the block

<a name='P-Nimiq-Models-Block-Transactions'></a>
### Transactions `property`

##### Summary

Array of transactions. Either represented by the transaction hash or a Transaction object.

<a name='T-Nimiq-Models-BlockTemplate'></a>
## BlockTemplate `type`

##### Namespace

Nimiq.Models

##### Summary

Block template returned by the server.

<a name='P-Nimiq-Models-BlockTemplate-Body'></a>
### Body `property`

##### Summary

Block template body returned by the server.

<a name='P-Nimiq-Models-BlockTemplate-Header'></a>
### Header `property`

##### Summary

Block template header returned by the server.

<a name='P-Nimiq-Models-BlockTemplate-Interlink'></a>
### Interlink `property`

##### Summary

Hex-encoded interlink.

<a name='P-Nimiq-Models-BlockTemplate-Target'></a>
### Target `property`

##### Summary

Compact form of the hash target to submit a block to this client.

<a name='T-Nimiq-Models-BlockTemplateBody'></a>
## BlockTemplateBody `type`

##### Namespace

Nimiq.Models

##### Summary

Block template body returned by the server.

<a name='P-Nimiq-Models-BlockTemplateBody-ExtraData'></a>
### ExtraData `property`

##### Summary

Hex-encoded value of the extra data field.

<a name='P-Nimiq-Models-BlockTemplateBody-Hash'></a>
### Hash `property`

##### Summary

32-byte hex-encoded hash of the block body.

<a name='P-Nimiq-Models-BlockTemplateBody-MerkleHashes'></a>
### MerkleHashes `property`

##### Summary

Array of hex-encoded hashes that verify the path of the miner address in the merkle tree.
This can be used to change the miner address easily.

<a name='P-Nimiq-Models-BlockTemplateBody-MinerAddr'></a>
### MinerAddr `property`

##### Summary

20-byte hex-encoded miner address.

<a name='P-Nimiq-Models-BlockTemplateBody-PrunedAccounts'></a>
### PrunedAccounts `property`

##### Summary

Array of hex-encoded pruned accounts for this block.

<a name='P-Nimiq-Models-BlockTemplateBody-Transactions'></a>
### Transactions `property`

##### Summary

Array of hex-encoded transactions for this block.

<a name='T-Nimiq-Models-BlockTemplateHeader'></a>
## BlockTemplateHeader `type`

##### Namespace

Nimiq.Models

##### Summary

Block template header returned by the server.

<a name='P-Nimiq-Models-BlockTemplateHeader-AccountsHash'></a>
### AccountsHash `property`

##### Summary

32-byte hex-encoded hash of the accounts tree.

<a name='P-Nimiq-Models-BlockTemplateHeader-Height'></a>
### Height `property`

##### Summary

Height of the block in the block chain (also known as block number).

<a name='P-Nimiq-Models-BlockTemplateHeader-InterlinkHash'></a>
### InterlinkHash `property`

##### Summary

32-byte hex-encoded hash of the interlink.

<a name='P-Nimiq-Models-BlockTemplateHeader-NBits'></a>
### NBits `property`

##### Summary

Compact form of the hash target for this block.

<a name='P-Nimiq-Models-BlockTemplateHeader-PrevHash'></a>
### PrevHash `property`

##### Summary

32-byte hex-encoded hash of the previous block.

<a name='P-Nimiq-Models-BlockTemplateHeader-Version'></a>
### Version `property`

##### Summary

Version in block header.

<a name='T-Nimiq-Config'></a>
## Config `type`

##### Namespace

Nimiq

##### Summary

Used in initialization of NimiqClient class.

<a name='M-Nimiq-Config-#ctor-System-String,System-String,System-String,System-String,System-Int64-'></a>
### #ctor(scheme,user,password,host,port) `constructor`

##### Summary

Constructor.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| scheme | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Protocol squeme, `"http"` or `"https"`. |
| user | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Authorized user. |
| password | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Password for the authorized user. |
| host | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Host IP address. |
| port | [System.Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64') | Host port. |

<a name='P-Nimiq-Config-Host'></a>
### Host `property`

##### Summary

Host IP address.

<a name='P-Nimiq-Config-Password'></a>
### Password `property`

##### Summary

Password for the authorized user.

<a name='P-Nimiq-Config-Port'></a>
### Port `property`

##### Summary

Host port.

<a name='P-Nimiq-Config-Scheme'></a>
### Scheme `property`

##### Summary

Protocol squeme, `"http"` or `"https"`.

<a name='P-Nimiq-Config-User'></a>
### User `property`

##### Summary

Authorized user.

<a name='T-Nimiq-Models-ConsensusState'></a>
## ConsensusState `type`

##### Namespace

Nimiq.Models

##### Summary

Consensus state returned by the server.

<a name='F-Nimiq-Models-ConsensusState-Connecting'></a>
### Connecting `constants`

##### Summary

Connecting.

<a name='F-Nimiq-Models-ConsensusState-Established'></a>
### Established `constants`

##### Summary

Consensus established.

<a name='F-Nimiq-Models-ConsensusState-Syncing'></a>
### Syncing `constants`

##### Summary

Syncing blocks.

<a name='T-Nimiq-Models-HTLC'></a>
## HTLC `type`

##### Namespace

Nimiq.Models

##### Summary

Hashed Timelock Contract object returned by the server.

<a name='P-Nimiq-Models-HTLC-HashAlgorithm'></a>
### HashAlgorithm `property`

##### Summary

Hash algorithm.

<a name='P-Nimiq-Models-HTLC-HashCount'></a>
### HashCount `property`

##### Summary

Number of hashes this HTLC is split into.

<a name='P-Nimiq-Models-HTLC-HashRoot'></a>
### HashRoot `property`

##### Summary

Hex-encoded 32 byte hash root.

<a name='P-Nimiq-Models-HTLC-Recipient'></a>
### Recipient `property`

##### Summary

Hex-encoded 20 byte address of the recipient of the HTLC.

<a name='P-Nimiq-Models-HTLC-RecipientAddress'></a>
### RecipientAddress `property`

##### Summary

User friendly address (NQ-address) of the recipient of the HTLC.

<a name='P-Nimiq-Models-HTLC-Sender'></a>
### Sender `property`

##### Summary

Hex-encoded 20 byte address of the sender of the HTLC.

<a name='P-Nimiq-Models-HTLC-SenderAddress'></a>
### SenderAddress `property`

##### Summary

User friendly address (NQ-address) of the sender of the HTLC.

<a name='P-Nimiq-Models-HTLC-Timeout'></a>
### Timeout `property`

##### Summary

Block after which the contract can only be used by the original sender to recover funds.

<a name='P-Nimiq-Models-HTLC-TotalAmount'></a>
### TotalAmount `property`

##### Summary

The total amount (in smallest unit) that was provided at the contract creation.

<a name='T-Nimiq-InternalErrorException'></a>
## InternalErrorException `type`

##### Namespace

Nimiq

##### Summary

Internal error during a JSON RPC request.

<a name='M-Nimiq-InternalErrorException-#ctor-System-String-'></a>
### #ctor(message) `constructor`

##### Summary

Constructor.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| message | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Meessage for the error. |

<a name='T-Nimiq-JsonElementExtensions'></a>
## JsonElementExtensions `type`

##### Namespace

Nimiq

##### Summary

Class Extensions

<a name='M-Nimiq-JsonElementExtensions-GetObject-System-Text-Json-JsonElement-'></a>
### GetObject() `method`

##### Summary

Convert a JsonElement into its underlying objects.

##### Parameters

This method has no parameters.

<a name='M-Nimiq-JsonElementExtensions-GetObject``1-System-Text-Json-JsonElement-'></a>
### GetObject\`\`1() `method`

##### Summary

Convert a JsonElement into its underlying object of a given type.

##### Parameters

This method has no parameters.

<a name='T-Nimiq-LogLevel'></a>
## LogLevel `type`

##### Namespace

Nimiq

##### Summary

Used to set the log level in the JSONRPC server.

<a name='F-Nimiq-LogLevel-Assert'></a>
### Assert `constants`

##### Summary

Assertions level log.

<a name='F-Nimiq-LogLevel-Debug'></a>
### Debug `constants`

##### Summary

Debugging level log.

<a name='F-Nimiq-LogLevel-Error'></a>
### Error `constants`

##### Summary

Error level log.

<a name='F-Nimiq-LogLevel-Info'></a>
### Info `constants`

##### Summary

Info level log.

<a name='F-Nimiq-LogLevel-Trace'></a>
### Trace `constants`

##### Summary

Trace level log.

<a name='F-Nimiq-LogLevel-Verbose'></a>
### Verbose `constants`

##### Summary

Verbose level log.

<a name='F-Nimiq-LogLevel-Warn'></a>
### Warn `constants`

##### Summary

Warning level log.

<a name='T-Nimiq-Models-MempoolInfo'></a>
## MempoolInfo `type`

##### Namespace

Nimiq.Models

##### Summary

Mempool information returned by the server.

<a name='P-Nimiq-Models-MempoolInfo-Buckets'></a>
### Buckets `property`

##### Summary

Array containing a subset of fee per byte buckets from `[10000, 5000, 2000, 1000, 500, 200, 100, 50, 20, 10, 5, 2, 1, 0]` that currently have more than one transaction.

<a name='P-Nimiq-Models-MempoolInfo-Total'></a>
### Total `property`

##### Summary

Total number of pending transactions in mempool.

<a name='P-Nimiq-Models-MempoolInfo-TransactionsPerBucket'></a>
### TransactionsPerBucket `property`

##### Summary

Number of transaction in the bucket. A transaction is assigned to the highest bucket of a value lower than its fee per byte value.

<a name='T-Nimiq-NimiqClient'></a>
## NimiqClient `type`

##### Namespace

Nimiq

##### Summary

Nimiq JSONRPC Client

<a name='M-Nimiq-NimiqClient-#ctor-Nimiq-Config-'></a>
### #ctor(config) `constructor`

##### Summary

Client initialization from a Config structure.
When no parameter is given, it uses de default configuration in the server (`http://:@127.0.0.1:8648`).

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| config | [Nimiq.Config](#T-Nimiq-Config 'Nimiq.Config') | Options used for the configuration. |

<a name='M-Nimiq-NimiqClient-#ctor-System-String,System-String,System-String,System-String,System-Int64,System-Net-Http-HttpClient-'></a>
### #ctor(scheme,user,password,host,port,client) `constructor`

##### Summary

Initialization.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| scheme | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Protocol squeme, `"http"` or `"https"`. |
| user | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Authorized user. |
| password | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Password for the authorized user. |
| host | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Host IP address. |
| port | [System.Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64') | Host port. |
| client | [System.Net.Http.HttpClient](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Net.Http.HttpClient 'System.Net.Http.HttpClient') | Used to make all requests. If ommited the an instance of HttpClient is automaticaly create. |

<a name='P-Nimiq-NimiqClient-Auth'></a>
### Auth `property`

##### Summary

Base64 string containing authentication parameters.

<a name='P-Nimiq-NimiqClient-Client'></a>
### Client `property`

##### Summary

HttpClient used for HTTP requests sent to the JSONRPC server.

<a name='P-Nimiq-NimiqClient-Id'></a>
### Id `property`

##### Summary

Number in the sequence for the next request.

<a name='P-Nimiq-NimiqClient-Url'></a>
### Url `property`

##### Summary

URL of the JSONRPC server.

<a name='M-Nimiq-NimiqClient-Accounts'></a>
### Accounts() `method`

##### Summary

Returns a list of addresses owned by client.

##### Returns

Array of Accounts owned by the client.

##### Parameters

This method has no parameters.

<a name='M-Nimiq-NimiqClient-BlockNumber'></a>
### BlockNumber() `method`

##### Summary

Returns the height of most recent block.

##### Returns

The current block height the client is on.

##### Parameters

This method has no parameters.

<a name='M-Nimiq-NimiqClient-Call``1-System-String,System-Object[]-'></a>
### Call\`\`1(method,parameters) `method`

##### Summary

Used in all JSONRPC requests to fetch the data.

##### Returns

If succesfull, returns the model reperestation of the result, `null` otherwise.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| method | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | JSONRPC method. |
| parameters | [System.Object[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object[] 'System.Object[]') | Parameters used by the request. |

<a name='M-Nimiq-NimiqClient-Consensus'></a>
### Consensus() `method`

##### Summary

Returns information on the current consensus state.

##### Returns

Consensus state. `"established"` is the value for a good state, other values indicate bad.

##### Parameters

This method has no parameters.

<a name='M-Nimiq-NimiqClient-Constant-System-String,System-Nullable{System-Int64}-'></a>
### Constant(constant,value) `method`

##### Summary

Returns or overrides a constant value.
When no parameter is given, it returns the value of the constant. When giving a value as parameter,
it sets the constant to the given value. To reset the constant use `resetConstant()` instead.

##### Returns

The value of the constant.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| constant | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The class and name of the constant (format should be `"Class.CONSTANT"`). |
| value | [System.Nullable{System.Int64}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Nullable 'System.Nullable{System.Int64}') | The new value of the constant. |

<a name='M-Nimiq-NimiqClient-CreateAccount'></a>
### CreateAccount() `method`

##### Summary

Creates a new account and stores its private key in the client store.

##### Returns

Information on the wallet that was created using the command.

##### Parameters

This method has no parameters.

<a name='M-Nimiq-NimiqClient-CreateRawTransaction-Nimiq-Models-OutgoingTransaction-'></a>
### CreateRawTransaction(transaction) `method`

##### Summary

Creates and signs a transaction without sending it.
The transaction can then be send via `sendRawTransaction()` without accidentally replaying it.

##### Returns

Hex-encoded transaction.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| transaction | [Nimiq.Models.OutgoingTransaction](#T-Nimiq-Models-OutgoingTransaction 'Nimiq.Models.OutgoingTransaction') | The transaction object. |

<a name='M-Nimiq-NimiqClient-GetAccount-System-String-'></a>
### GetAccount(address) `method`

##### Summary

Returns details for the account of given address.

##### Returns

Details about the account. Returns the default empty basic account for non-existing accounts.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| address | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Address to get account details. |

<a name='M-Nimiq-NimiqClient-GetBalance-System-String-'></a>
### GetBalance(address) `method`

##### Summary

Returns the balance of the account of given address.

##### Returns

The current balance at the specified address (in smalest unit).

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| address | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Address to check for balance. |

<a name='M-Nimiq-NimiqClient-GetBlockByHash-System-String,System-Nullable{System-Boolean}-'></a>
### GetBlockByHash(hash,fullTransactions) `method`

##### Summary

Returns information about a block by hash.

##### Returns

A block object or `null` when no block was found.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| hash | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Hash of the block to gather information on. |
| fullTransactions | [System.Nullable{System.Boolean}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Nullable 'System.Nullable{System.Boolean}') | If `true` it returns the full transaction objects, if `false` only the hashes of the transactions. |

<a name='M-Nimiq-NimiqClient-GetBlockByNumber-System-Int32,System-Nullable{System-Boolean}-'></a>
### GetBlockByNumber(height,fullTransactions) `method`

##### Summary

Returns information about a block by block number.

##### Returns

A block object or `null` when no block was found.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| height | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The height of the block to gather information on. |
| fullTransactions | [System.Nullable{System.Boolean}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Nullable 'System.Nullable{System.Boolean}') | If `true` it returns the full transaction objects, if `false` only the hashes of the transactions. |

<a name='M-Nimiq-NimiqClient-GetBlockTemplate-System-String,System-String-'></a>
### GetBlockTemplate(address,extraData) `method`

##### Summary

Returns a template to build the next block for mining.
This will consider pool instructions when connected to a pool.
If `address` and `extraData` are provided the values are overriden.

##### Returns

A block template object.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| address | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The address to use as a miner for this block. This overrides the address provided during startup or from the pool. |
| extraData | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Hex-encoded value for the extra data field. This overrides the extra data provided during startup or from the pool. |

<a name='M-Nimiq-NimiqClient-GetBlockTransactionCountByHash-System-String-'></a>
### GetBlockTransactionCountByHash(hash) `method`

##### Summary

Returns the number of transactions in a block from a block matching the given block hash.

##### Returns

Number of transactions in the block found, or `null`, when no block was found.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| hash | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Hash of the block. |

<a name='M-Nimiq-NimiqClient-GetBlockTransactionCountByNumber-System-Int64-'></a>
### GetBlockTransactionCountByNumber(height) `method`

##### Summary

Returns the number of transactions in a block matching the given block number.

##### Returns

Number of transactions in the block found, or `null`, when no block was found.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| height | [System.Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64') | Height of the block. |

<a name='M-Nimiq-NimiqClient-GetRawTransactionInfo-System-String-'></a>
### GetRawTransactionInfo(transaction) `method`

##### Summary

Deserializes hex-encoded transaction and returns a transaction object.

##### Returns

The transaction object.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| transaction | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The hex encoded signed transaction. |

<a name='M-Nimiq-NimiqClient-GetTransactionByBlockHashAndIndex-System-String,System-Int64-'></a>
### GetTransactionByBlockHashAndIndex(hash,index) `method`

##### Summary

Returns information about a transaction by block hash and transaction index position.

##### Returns

A transaction object or `null` when no transaction was found.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| hash | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Hash of the block containing the transaction. |
| index | [System.Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64') | Index of the transaction in the block. |

<a name='M-Nimiq-NimiqClient-GetTransactionByBlockNumberAndIndex-System-Int64,System-Int64-'></a>
### GetTransactionByBlockNumberAndIndex(height,index) `method`

##### Summary

Returns information about a transaction by block number and transaction index position.

##### Returns

A transaction object or `null` when no transaction was found.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| height | [System.Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64') | Height of the block containing the transaction. |
| index | [System.Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64') | Index of the transaction in the block. |

<a name='M-Nimiq-NimiqClient-GetTransactionByHash-System-String-'></a>
### GetTransactionByHash(hash) `method`

##### Summary

Returns the information about a transaction requested by transaction hash.

##### Returns

A transaction object or `null` when no transaction was found.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| hash | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Hash of a transaction. |

<a name='M-Nimiq-NimiqClient-GetTransactionReceipt-System-String-'></a>
### GetTransactionReceipt(hash) `method`

##### Summary

Returns the receipt of a transaction by transaction hash.

##### Returns

A transaction receipt object, or `null` when no receipt was found.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| hash | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Hash of a transaction. |

<a name='M-Nimiq-NimiqClient-GetTransactionsByAddress-System-String,System-Nullable{System-Int64}-'></a>
### GetTransactionsByAddress(address,numberOfTransactions) `method`

##### Summary

Returns the latest transactions successfully performed by or for an address.
Note that this information might change when blocks are rewinded on the local state due to forks.

##### Returns

Array of transactions linked to the requested address.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| address | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Address of which transactions should be gathered. |
| numberOfTransactions | [System.Nullable{System.Int64}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Nullable 'System.Nullable{System.Int64}') | Number of transactions that shall be returned. |

<a name='M-Nimiq-NimiqClient-GetWork-System-String,System-String-'></a>
### GetWork(address,extraData) `method`

##### Summary

Returns instructions to mine the next block. This will consider pool instructions when connected to a pool.

##### Returns

Mining work instructions.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| address | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The address to use as a miner for this block. This overrides the address provided during startup or from the pool. |
| extraData | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Hex-encoded value for the extra data field. This overrides the extra data provided during startup or from the pool. |

<a name='M-Nimiq-NimiqClient-Hashrate'></a>
### Hashrate() `method`

##### Summary

Returns the number of hashes per second that the node is mining with.

##### Returns

Number of hashes per second.

##### Parameters

This method has no parameters.

<a name='M-Nimiq-NimiqClient-Init-System-String,System-String,System-String,System-String,System-Int64,System-Net-Http-HttpClient-'></a>
### Init(scheme,user,password,host,port,client) `method`

##### Summary

Designated initializer for the client.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| scheme | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Protocol squeme, `"http"` or `"https"`. |
| user | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Authorized user. |
| password | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Password for the authorized user. |
| host | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Host IP address. |
| port | [System.Int64](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int64 'System.Int64') | Host port. |
| client | [System.Net.Http.HttpClient](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Net.Http.HttpClient 'System.Net.Http.HttpClient') | Used to make all requests. If ommited the an instance of HttpClient is automaticaly create. |

<a name='M-Nimiq-NimiqClient-Log-System-String,Nimiq-LogLevel-'></a>
### Log(tag,level) `method`

##### Summary

Sets the log level of the node.

##### Returns

`true` if the log level was changed, `false` otherwise.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| tag | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Tag: If `"*"` the log level is set globally, otherwise the log level is applied only on this tag. |
| level | [Nimiq.LogLevel](#T-Nimiq-LogLevel 'Nimiq.LogLevel') | Minimum log level to display. |

<a name='M-Nimiq-NimiqClient-Mempool'></a>
### Mempool() `method`

##### Summary

Returns information on the current mempool situation. This will provide an overview of the number of transactions sorted into buckets based on their fee per byte (in smallest unit).

##### Returns

Mempool information.

##### Parameters

This method has no parameters.

<a name='M-Nimiq-NimiqClient-MempoolContent-System-Nullable{System-Boolean}-'></a>
### MempoolContent(fullTransactions) `method`

##### Summary

Returns transactions that are currently in the mempool.

##### Returns

Array of transactions (either represented by the transaction hash or a transaction object).

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| fullTransactions | [System.Nullable{System.Boolean}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Nullable 'System.Nullable{System.Boolean}') | If `true` includes full transactions, if `false` includes only transaction hashes. |

<a name='M-Nimiq-NimiqClient-MinFeePerByte-System-Nullable{System-Int32}-'></a>
### MinFeePerByte(fee) `method`

##### Summary

Returns or sets the minimum fee per byte.
When no parameter is given, it returns the current minimum fee per byte.
When a value is given as parameter, it sets the minimum fee per byte to that value.

##### Returns

The new minimum fee per byte.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| fee | [System.Nullable{System.Int32}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Nullable 'System.Nullable{System.Int32}') | The new minimum fee per byte. |

<a name='M-Nimiq-NimiqClient-MinerAddress'></a>
### MinerAddress() `method`

##### Summary

Returns the miner address.

##### Returns

The miner address configured on the node.

##### Parameters

This method has no parameters.

<a name='M-Nimiq-NimiqClient-MinerThreads-System-Nullable{System-Int64}-'></a>
### MinerThreads(threads) `method`

##### Summary

Returns or sets the number of CPU threads for the miner.
When no parameter is given, it returns the current number of miner threads.
When a value is given as parameter, it sets the number of miner threads to that value.

##### Returns

The number of threads allocated for mining.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| threads | [System.Nullable{System.Int64}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Nullable 'System.Nullable{System.Int64}') | The number of threads to allocate for mining. |

<a name='M-Nimiq-NimiqClient-Mining-System-Nullable{System-Boolean}-'></a>
### Mining(state) `method`

##### Summary

Returns true if client is actively mining new blocks.
When no parameter is given, it returns the current state.
When a value is given as parameter, it sets the current state to that value.

##### Returns

`true` if the client is mining, otherwise `false`.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| state | [System.Nullable{System.Boolean}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Nullable 'System.Nullable{System.Boolean}') | The state to be set. |

<a name='M-Nimiq-NimiqClient-PeerCount'></a>
### PeerCount() `method`

##### Summary

Returns number of peers currently connected to the client.

##### Returns

Number of connected peers.

##### Parameters

This method has no parameters.

<a name='M-Nimiq-NimiqClient-PeerList'></a>
### PeerList() `method`

##### Summary

Returns list of peers known to the client.

##### Returns

The list of peers.

##### Parameters

This method has no parameters.

<a name='M-Nimiq-NimiqClient-PeerState-System-String,Nimiq-Models-PeerStateCommand-'></a>
### PeerState(address,command) `method`

##### Summary

Returns the state of the peer.
When no command is given, it returns peer state.
When a value is given for command, it sets the peer state to that value.

##### Returns

The current state of the peer.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| address | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The address of the peer. |
| command | [Nimiq.Models.PeerStateCommand](#T-Nimiq-Models-PeerStateCommand 'Nimiq.Models.PeerStateCommand') | The command to send. |

<a name='M-Nimiq-NimiqClient-Pool-System-Object-'></a>
### Pool(address) `method`

##### Summary

Returns or sets the mining pool.
When no parameter is given, it returns the current mining pool.
When a value is given as parameter, it sets the mining pool to that value.

##### Returns

The mining pool connection string, or `null` if not enabled.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| address | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | The mining pool connection string (`url:port`) or boolean to enable/disable pool mining. |

<a name='M-Nimiq-NimiqClient-PoolConfirmedBalance'></a>
### PoolConfirmedBalance() `method`

##### Summary

Returns the confirmed mining pool balance.

##### Returns

The confirmed mining pool balance (in smallest unit).

##### Parameters

This method has no parameters.

<a name='M-Nimiq-NimiqClient-PoolConnectionState'></a>
### PoolConnectionState() `method`

##### Summary

Returns the connection state to mining pool.

##### Returns

The mining pool connection state.

##### Parameters

This method has no parameters.

<a name='M-Nimiq-NimiqClient-ResetConstant-System-String-'></a>
### ResetConstant(constant) `method`

##### Summary

Resets the constant to default value.

##### Returns

The new value of the constant.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| constant | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Name of the constant. |

<a name='M-Nimiq-NimiqClient-SendRawTransaction-System-String-'></a>
### SendRawTransaction(transaction) `method`

##### Summary

Sends a signed message call transaction or a contract creation, if the data field contains code.

##### Returns

The Hex-encoded transaction hash.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| transaction | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The hex encoded signed transaction |

<a name='M-Nimiq-NimiqClient-SendTransaction-Nimiq-Models-OutgoingTransaction-'></a>
### SendTransaction(transaction) `method`

##### Summary

Creates new message call transaction or a contract creation, if the data field contains code.

##### Returns

The Hex-encoded transaction hash.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| transaction | [Nimiq.Models.OutgoingTransaction](#T-Nimiq-Models-OutgoingTransaction 'Nimiq.Models.OutgoingTransaction') | The hex encoded signed transaction |

<a name='M-Nimiq-NimiqClient-SubmitBlock-System-String-'></a>
### SubmitBlock(block) `method`

##### Summary

Submits a block to the node. When the block is valid, the node will forward it to other nodes in the network.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| block | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Hex-encoded full block (including header, interlink and body). When submitting work from getWork, remember to include the suffix. |

<a name='M-Nimiq-NimiqClient-Syncing'></a>
### Syncing() `method`

##### Summary

Returns an object with data about the sync status or `false`.

##### Returns

An object with sync status data or `false`, when not syncing.

##### Parameters

This method has no parameters.

<a name='T-Nimiq-Models-OutgoingTransaction'></a>
## OutgoingTransaction `type`

##### Namespace

Nimiq.Models

##### Summary

Used to pass the data to send transaccions.

<a name='P-Nimiq-Models-OutgoingTransaction-Data'></a>
### Data `property`

##### Summary

Hex-encoded contract parameters or a message.

<a name='P-Nimiq-Models-OutgoingTransaction-Fee'></a>
### Fee `property`

##### Summary

Integer of the fee (in smallest unit) for this transaction.

<a name='P-Nimiq-Models-OutgoingTransaction-From'></a>
### From `property`

##### Summary

The address the transaction is send from.

<a name='P-Nimiq-Models-OutgoingTransaction-FromType'></a>
### FromType `property`

##### Summary

The account type at the given address.

<a name='P-Nimiq-Models-OutgoingTransaction-To'></a>
### To `property`

##### Summary

The address the transaction is directed to.

<a name='P-Nimiq-Models-OutgoingTransaction-ToType'></a>
### ToType `property`

##### Summary

The account type at the given address.

<a name='P-Nimiq-Models-OutgoingTransaction-Value'></a>
### Value `property`

##### Summary

Integer of the value (in smallest unit) sent with this transaction.

<a name='T-Nimiq-Models-Peer'></a>
## Peer `type`

##### Namespace

Nimiq.Models

##### Summary

Peer information returned by the server.

<a name='P-Nimiq-Models-Peer-Address'></a>
### Address `property`

##### Summary

Peer address.

<a name='P-Nimiq-Models-Peer-AddressState'></a>
### AddressState `property`

##### Summary

Peer address state.

<a name='P-Nimiq-Models-Peer-ConnectionState'></a>
### ConnectionState `property`

##### Summary

Peer connection state.

<a name='P-Nimiq-Models-Peer-HeadHash'></a>
### HeadHash `property`

##### Summary

Hash of the head block of the peer.

<a name='P-Nimiq-Models-Peer-Id'></a>
### Id `property`

##### Summary

Peer id.

<a name='P-Nimiq-Models-Peer-Latency'></a>
### Latency `property`

##### Summary

Latency to the peer.

<a name='P-Nimiq-Models-Peer-Rx'></a>
### Rx `property`

##### Summary

Received bytes.

<a name='P-Nimiq-Models-Peer-TimeOffset'></a>
### TimeOffset `property`

##### Summary

Time offset with the peer (in miliseconds).

<a name='P-Nimiq-Models-Peer-Tx'></a>
### Tx `property`

##### Summary

Sent bytes.

<a name='P-Nimiq-Models-Peer-Version'></a>
### Version `property`

##### Summary

Node version the peer is running.

<a name='T-Nimiq-Models-PeerAddressState'></a>
## PeerAddressState `type`

##### Namespace

Nimiq.Models

##### Summary

Peer address state returned by the server.

<a name='F-Nimiq-Models-PeerAddressState-banned'></a>
### banned `constants`

##### Summary

Balled peer.

<a name='F-Nimiq-Models-PeerAddressState-established'></a>
### established `constants`

##### Summary

Established peer.

<a name='F-Nimiq-Models-PeerAddressState-failed'></a>
### failed `constants`

##### Summary

Peer failed.

<a name='F-Nimiq-Models-PeerAddressState-new'></a>
### new `constants`

##### Summary

New peer.

<a name='F-Nimiq-Models-PeerAddressState-tried'></a>
### tried `constants`

##### Summary

Already tried peer.

<a name='T-Nimiq-Models-PeerConnectionState'></a>
## PeerConnectionState `type`

##### Namespace

Nimiq.Models

##### Summary

Peer connection state returned by the server.

<a name='F-Nimiq-Models-PeerConnectionState-closed'></a>
### closed `constants`

##### Summary

Connection closed.

<a name='F-Nimiq-Models-PeerConnectionState-connected'></a>
### connected `constants`

##### Summary

Connected.

<a name='F-Nimiq-Models-PeerConnectionState-connecting'></a>
### connecting `constants`

##### Summary

Connecting.

<a name='F-Nimiq-Models-PeerConnectionState-established'></a>
### established `constants`

##### Summary

Connection established.

<a name='F-Nimiq-Models-PeerConnectionState-negotiating'></a>
### negotiating `constants`

##### Summary

Negotiating connection.

<a name='F-Nimiq-Models-PeerConnectionState-new'></a>
### new `constants`

##### Summary

New connection.

<a name='T-Nimiq-Models-PeerStateCommand'></a>
## PeerStateCommand `type`

##### Namespace

Nimiq.Models

##### Summary

Commands to change the state of a peer.

<a name='F-Nimiq-Models-PeerStateCommand-Ban'></a>
### Ban `constants`

##### Summary

Ban.

<a name='F-Nimiq-Models-PeerStateCommand-Connect'></a>
### Connect `constants`

##### Summary

Connect.

<a name='F-Nimiq-Models-PeerStateCommand-Disconnect'></a>
### Disconnect `constants`

##### Summary

Disconnect.

<a name='F-Nimiq-Models-PeerStateCommand-Unban'></a>
### Unban `constants`

##### Summary

Unban.

<a name='T-Nimiq-Models-PoolConnectionState'></a>
## PoolConnectionState `type`

##### Namespace

Nimiq.Models

##### Summary

Pool connection state information returned by the server.

<a name='F-Nimiq-Models-PoolConnectionState-closed'></a>
### closed `constants`

##### Summary

Closed.

<a name='F-Nimiq-Models-PoolConnectionState-connected'></a>
### connected `constants`

##### Summary

Connected.

<a name='F-Nimiq-Models-PoolConnectionState-connecting'></a>
### connecting `constants`

##### Summary

Connecting.

<a name='T-Nimiq-NimiqClient-RawAccount'></a>
## RawAccount `type`

##### Namespace

Nimiq.NimiqClient

##### Summary

Nimiq account returned by the server. The especific type can obtained with the cast operator.

<a name='T-Nimiq-RemoteErrorException'></a>
## RemoteErrorException `type`

##### Namespace

Nimiq

##### Summary

Exception on the remote server.

<a name='M-Nimiq-RemoteErrorException-#ctor-System-String-'></a>
### #ctor(message) `constructor`

##### Summary

Constructor.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| message | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Meessage for the error. |

<a name='T-Nimiq-ResponseError'></a>
## ResponseError `type`

##### Namespace

Nimiq

##### Summary

Error returned in the response for the JSONRPC the server.

<a name='P-Nimiq-ResponseError-Code'></a>
### Code `property`

##### Summary

Code of the returned error.

<a name='P-Nimiq-ResponseError-Message'></a>
### Message `property`

##### Summary

Message of the returned error.

<a name='T-Nimiq-NimiqClient-Root`1'></a>
## Root\`1 `type`

##### Namespace

Nimiq.NimiqClient

##### Summary

Used to decode the JSONRPC response returned by the server.

<a name='T-Nimiq-StringEnumeration'></a>
## StringEnumeration `type`

##### Namespace

Nimiq

##### Summary

Abstract base class used in string enumerations.

<a name='M-Nimiq-StringEnumeration-#ctor-System-String-'></a>
### #ctor(value) `constructor`

##### Summary

Constructor.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The associated value. |

<a name='P-Nimiq-StringEnumeration-Value'></a>
### Value `property`

##### Summary

Associated value.

<a name='M-Nimiq-StringEnumeration-Equals-System-Object-'></a>
### Equals(obj) `method`

##### Summary

Test whether a StringEnumeration is equal to another object.

##### Returns

true if the objects are equal.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| obj | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | Another object. |

<a name='M-Nimiq-StringEnumeration-GetHashCode'></a>
### GetHashCode() `method`

##### Summary

Get the hash code of the associated value.

##### Returns

An integer value representing the hash of the associated value.

##### Parameters

This method has no parameters.

<a name='M-Nimiq-StringEnumeration-ToString'></a>
### ToString() `method`

##### Summary

Get the string associated value.

##### Returns

string object.

##### Parameters

This method has no parameters.

<a name='M-Nimiq-StringEnumeration-op_Equality-Nimiq-StringEnumeration,System-Object-'></a>
### op_Equality(a,b) `method`

##### Summary

Test whether a StringEnumeration is equal to another object.

##### Returns

true if the two objects are equal.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| a | [Nimiq.StringEnumeration](#T-Nimiq-StringEnumeration 'Nimiq.StringEnumeration') | StringEnumeration object. |
| b | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | Another object. |

<a name='M-Nimiq-StringEnumeration-op_Implicit-Nimiq-StringEnumeration-~System-String'></a>
### op_Implicit(obj) `method`

##### Summary

Implicit conversion to string.

##### Returns

string object.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| obj | [Nimiq.StringEnumeration)~System.String](#T-Nimiq-StringEnumeration-~System-String 'Nimiq.StringEnumeration)~System.String') | And StringEnumeration object. |

<a name='M-Nimiq-StringEnumeration-op_Inequality-Nimiq-StringEnumeration,System-Object-'></a>
### op_Inequality(a,b) `method`

##### Summary

Test whether a StringEnumeration is different to other object.

##### Returns

true if the two objects are different.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| a | [Nimiq.StringEnumeration](#T-Nimiq-StringEnumeration 'Nimiq.StringEnumeration') | StringEnumeration object. |
| b | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | Another object. |

<a name='T-Nimiq-Models-SyncStatus'></a>
## SyncStatus `type`

##### Namespace

Nimiq.Models

##### Summary

Syncing status returned by the server.

<a name='P-Nimiq-Models-SyncStatus-CurrentBlock'></a>
### CurrentBlock `property`

##### Summary

The current block, same as blockNumber.

<a name='P-Nimiq-Models-SyncStatus-HighestBlock'></a>
### HighestBlock `property`

##### Summary

The estimated highest block.

<a name='P-Nimiq-Models-SyncStatus-StartingBlock'></a>
### StartingBlock `property`

##### Summary

The block at which the import started (will only be reset, after the sync reached his head).

<a name='T-Nimiq-Models-Transaction'></a>
## Transaction `type`

##### Namespace

Nimiq.Models

##### Summary

Transaction returned by the server.

<a name='P-Nimiq-Models-Transaction-BlockHash'></a>
### BlockHash `property`

##### Summary

Hex-encoded hash of the block containing the transaction.

<a name='P-Nimiq-Models-Transaction-BlockNumber'></a>
### BlockNumber `property`

##### Summary

Height of the block containing the transaction.

<a name='P-Nimiq-Models-Transaction-Confirmations'></a>
### Confirmations `property`

##### Summary

Number of confirmations of the block containing the transaction.

<a name='P-Nimiq-Models-Transaction-Data'></a>
### Data `property`

##### Summary

Hex-encoded contract parameters or a message.

<a name='P-Nimiq-Models-Transaction-Fee'></a>
### Fee `property`

##### Summary

Integer of the fee (in smallest unit) for this transaction.

<a name='P-Nimiq-Models-Transaction-Flags'></a>
### Flags `property`

##### Summary

Bit-encoded transaction flags.

<a name='P-Nimiq-Models-Transaction-From'></a>
### From `property`

##### Summary

Hex-encoded address of the sending account.

<a name='P-Nimiq-Models-Transaction-FromAddress'></a>
### FromAddress `property`

##### Summary

Nimiq user friendly address (NQ-address) of the sending account.

<a name='P-Nimiq-Models-Transaction-Hash'></a>
### Hash `property`

##### Summary

Hex-encoded hash of the transaction.

<a name='P-Nimiq-Models-Transaction-Timestamp'></a>
### Timestamp `property`

##### Summary

UNIX timestamp of the block containing the transaction.

<a name='P-Nimiq-Models-Transaction-To'></a>
### To `property`

##### Summary

Hex-encoded address of the recipient account.

<a name='P-Nimiq-Models-Transaction-ToAddress'></a>
### ToAddress `property`

##### Summary

Nimiq user friendly address (NQ-address) of the recipient account.

<a name='P-Nimiq-Models-Transaction-TransactionIndex'></a>
### TransactionIndex `property`

##### Summary

Index of the transaction in the block.

<a name='P-Nimiq-Models-Transaction-Value'></a>
### Value `property`

##### Summary

Integer of the value (in smallest unit) sent with this transaction.

<a name='T-Nimiq-Models-TransactionReceipt'></a>
## TransactionReceipt `type`

##### Namespace

Nimiq.Models

##### Summary

Transaction receipt returned by the server.

<a name='P-Nimiq-Models-TransactionReceipt-BlockHash'></a>
### BlockHash `property`

##### Summary

Hex-encoded hash of the block where this transaction was in.

<a name='P-Nimiq-Models-TransactionReceipt-BlockNumber'></a>
### BlockNumber `property`

##### Summary

Block number where this transaction was in.

<a name='P-Nimiq-Models-TransactionReceipt-Confirmations'></a>
### Confirmations `property`

##### Summary

Number of confirmations for this transaction (number of blocks on top of the block where this transaction was in).

<a name='P-Nimiq-Models-TransactionReceipt-Timestamp'></a>
### Timestamp `property`

##### Summary

Timestamp of the block where this transaction was in.

<a name='P-Nimiq-Models-TransactionReceipt-TransactionHash'></a>
### TransactionHash `property`

##### Summary

Hex-encoded hash of the transaction.

<a name='P-Nimiq-Models-TransactionReceipt-TransactionIndex'></a>
### TransactionIndex `property`

##### Summary

Integer of the transactions index position in the block.

<a name='T-Nimiq-Models-VestingContract'></a>
## VestingContract `type`

##### Namespace

Nimiq.Models

##### Summary

Vesting contract object returned by the server.

<a name='P-Nimiq-Models-VestingContract-Owner'></a>
### Owner `property`

##### Summary

Hex-encoded 20 byte address of the owner of the vesting contract.

<a name='P-Nimiq-Models-VestingContract-OwnerAddress'></a>
### OwnerAddress `property`

##### Summary

User friendly address (NQ-address) of the owner of the vesting contract.

<a name='P-Nimiq-Models-VestingContract-VestingStart'></a>
### VestingStart `property`

##### Summary

The block that the vesting contracted commenced.

<a name='P-Nimiq-Models-VestingContract-VestingStepAmount'></a>
### VestingStepAmount `property`

##### Summary

The amount (in smallest unit) released every vestingStepBlocks blocks.

<a name='P-Nimiq-Models-VestingContract-VestingStepBlocks'></a>
### VestingStepBlocks `property`

##### Summary

The number of blocks after which some part of the vested funds is released.

<a name='P-Nimiq-Models-VestingContract-VestingTotalAmount'></a>
### VestingTotalAmount `property`

##### Summary

The total amount (in smallest unit) that was provided at the contract creation.

<a name='T-Nimiq-Models-Wallet'></a>
## Wallet `type`

##### Namespace

Nimiq.Models

##### Summary

Nimiq wallet returned by the server.

<a name='P-Nimiq-Models-Wallet-Address'></a>
### Address `property`

##### Summary

User friendly address (NQ-address).

<a name='P-Nimiq-Models-Wallet-Id'></a>
### Id `property`

##### Summary

Hex-encoded 20 byte address.

<a name='P-Nimiq-Models-Wallet-PrivateKey'></a>
### PrivateKey `property`

##### Summary

Hex-encoded 32 byte Ed25519 private key.

<a name='P-Nimiq-Models-Wallet-PublicKey'></a>
### PublicKey `property`

##### Summary

Hex-encoded 32 byte Ed25519 public key.

<a name='T-Nimiq-Models-WorkInstructions'></a>
## WorkInstructions `type`

##### Namespace

Nimiq.Models

##### Summary

Work instructions receipt returned by the server.

<a name='P-Nimiq-Models-WorkInstructions-Algorithm'></a>
### Algorithm `property`

##### Summary

Field to describe the algorithm used to mine the block. Always nimiq-argon2 for now.

<a name='P-Nimiq-Models-WorkInstructions-Data'></a>
### Data `property`

##### Summary

Hex-encoded block header. This is what should be passed through the hash function.
The last 4 bytes describe the nonce, the 4 bytes before are the current timestamp.
Most implementations allow the miner to arbitrarily choose the nonce and to update the timestamp without requesting new work instructions.

<a name='P-Nimiq-Models-WorkInstructions-Suffix'></a>
### Suffix `property`

##### Summary

Hex-encoded block without the header. When passing a mining result to submitBlock, append the suffix to the data string with selected nonce.

<a name='P-Nimiq-Models-WorkInstructions-Target'></a>
### Target `property`

##### Summary

Compact form of the hash target to submit a block to this client.
