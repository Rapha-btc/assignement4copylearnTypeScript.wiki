
import { Clarinet, Tx, Chain, Account, types } from 'https://deno.land/x/clarinet@v1.0.4/index.ts';
import { assertEquals } from 'https://deno.land/std@0.90.0/testing/asserts.ts';

Clarinet.test({
    name: "1. In a successful scenario: provide the avocado liquidity",
    async fn(chain: Chain, accounts: Map<string, Account>) {

        const deployer = accounts.get('deployer')!.address;//the devnet.toml decides who the deployer is
        const minter = accounts.get('wallet_1')!.address; // the minter
        // const farmer = accounts.get('wallet_2')!.address; // the farmer

        let block = chain.mineBlock([
            // Tx.contractCall(//let's mint some avocados!
            //     "avocado",
            //     "mint",
            //     [types.uint(1200)], //120 LPs - altruistic deployer
            //     deployer//it is not true that only the minter can mint - changed here for
            // )
            // Tx.contractCall(//let's mint some avocados!
            // "dex",
            // "provide-liquidity",
            // [types.principal('${deployer}.avocado'), types.uint(9990000000), types.uint(110000000)], //100 LPs - altruistic deployer
            // [types.principal(deployer.concat(".avocado")), types.uint(9990000000), types.uint(110000000)], //100 LPs - altruistic deployer
            // minter//it is not true that only the minter can mint
            // )
        ]);
        // assertEquals(block.receipts.length, 2);
        assertEquals(block.height, 2);//we have advanced from block genesis 1 to 2!
        console.log("the first avocado is ripe -------", block.receipts);
        //how do you test it is ok?
        // assertEquals(block.result, types.some(types.bool(true)));
        // assertStringIncludes(block.result, "(ok true)");
    },
});