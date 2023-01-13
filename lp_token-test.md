
import { Clarinet, Tx, Chain, Account, types } from 'https://deno.land/x/clarinet@v1.0.4/index.ts';
import { assertEquals } from 'https://deno.land/std@0.90.0/testing/asserts.ts';

Clarinet.test({
    name: "1. In a successful scenario:",
    async fn(chain: Chain, accounts: Map<string, Account>) {

        const deployer = accounts.get('deployer')!.address;//the devnet.toml decides who the deployer is
        const minter = accounts.get('wallet_1')!.address // the minter

        let block = chain.mineBlock([
            Tx.contractCall(//let's mint Mr. depoyer who is the only one who can mint fungible tokens
                "lp-token",
                "mint",
                [types.uint(100000000),types.principal(minter)],//100 LPs - altruistic deployer
                deployer//it is not true that only the minter can mint
            ),
        ]);
        assertEquals(block.receipts.length, 1);
        assertEquals(block.height, 2);//we have advance from block genesis 1 to 2!
        console.log("the first experience -------",block.receipts);
        //how do you test it is ok?
        // assertEquals(block.result, types.some(types.bool(true)));
        // assertStringIncludes(block.result, "(ok true)");
    },
});
Clarinet.test({
    name: "2. In a failure scenario:",
    async fn(chain: Chain, accounts: Map<string, Account>) {

        const deployer = accounts.get('deployer')!.address;//the devnet.toml decides who the deployer is
        const minter = accounts.get('wallet_1')!.address // the minter

        let block = chain.mineBlock([
            Tx.contractCall(//let's mint Mr. depoyer who is the only one who can mint fungible tokens
                "lp-token",
                "mint",
                [types.uint(0),types.principal(minter)],//0 LPs - not so altruistic deployer anymore
                deployer//it is not true that only the minter can mint
            ),
        ]);
        assertEquals(block.receipts.length, 1);
        assertEquals(block.height, 2);//we have advance from block genesis 1 to 2!
        console.log("the second experience-------", block.receipts);
        block.receipts[0].result.expectErr().expectUint(1); //cannot mint zero token that would be absurd
        //how do you test it is ok?
        // assertEquals(block.result, types.some(types.bool(true)));
        // assertStringIncludes(block.result, "(ok true)");
    },
});
Clarinet.test({
    name: "3. Minter should be deployer: only the FED prints!",
    async fn(chain: Chain, accounts: Map<string, Account>) {

        const deployer = accounts.get('deployer')!.address;//the devnet.toml decides who the deployer is
        const minter = accounts.get('wallet_1')!.address // the minter

        let block = chain.mineBlock([
            Tx.contractCall(//let's mint Mr. depoyer who is the only one who can mint fungible tokens
                "lp-token",
                "mint",
                [types.uint(0),types.principal(minter)],//0 LPs - not so altruistic deployer anymore
                minter//it is not true that only the minter can mint
            ),
        ]);
        assertEquals(block.receipts.length, 1);
        assertEquals(block.height, 2);//we have advance from block genesis 1 to 2!
        console.log("there is only 1 FED, and it's Satoshi-------", block.receipts);
        block.receipts[0].result.expectErr().expectUint(200); //cannot mint zero token that would be absurd
        //how do you test it is ok?
        // assertEquals(block.result, types.some(types.bool(true)));
        // assertStringIncludes(block.result, "(ok true)");
    },
});
