The high level steps to publishing an NFT on a marketplace are:

1. Create and set up the NFT Template
  - set media (video/audio/image)
  - set /public/asset_metadata information (title, display_title, edition, description, ...)
2. Add a contract
  - Using the CLI: `elv_live nft_add_contract`
3. Build the NFT
  - Using the CLI: `elv_live nft_build`
4. Add the NFT as an item to the marketplace
5. Add the item to a marketplace store section
6. Update the tenant's Eluvio Live objcect
7. Optionally publish to Eluvio Live