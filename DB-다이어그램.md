![땅땅땅db다이어그램](https://github.com/woowacourse-teams/2023-3-ddang/assets/96688810/26642d18-d01f-44fc-9abd-d932f5fa9b63)

추가한 인덱스
```sql
create index idx_auction_is_deleted_id_desc on auction(is_deleted, id desc); 
create index idx_auction_is_deleted_auctioneer_count_desc_id_desc on auction(is_deleted, auctioneer_count desc, id desc); 
create index idx_auction_is_deleted_closing_time_id_desc on auction(is_deleted, closing_time, id desc); 
create index idx_bid_bidder_id_auction_id on bid(bidder_id, auction_id); 
create fulltext index idx_auction_fulltext on auction(title);
```

- `create index idx_auction_is_deleted_id_desc on auction(is_deleted, id desc);`
    - 인덱스 적용 전
    ![image](https://github.com/woowacourse-teams/2023-3-ddang/assets/96688810/1a76f3d8-8525-48db-bec9-e5bd2fdde70e)
    - 인덱스 적용 후
    ![image](https://github.com/woowacourse-teams/2023-3-ddang/assets/96688810/0cf5db4c-ed01-4c95-8586-77e687ae082e)

- `create index idx_auction_is_deleted_auctioneer_count_desc_id_desc on auction(is_deleted, auctioneer_count desc, id desc);`
    - 인덱스 적용 전
    ![image](https://github.com/woowacourse-teams/2023-3-ddang/assets/96688810/e20e1687-c57d-4472-ba9f-05d2d6c7f04a)
    - 인덱스 적용 후
    ![image](https://github.com/woowacourse-teams/2023-3-ddang/assets/96688810/698ee084-74d2-427b-9694-d1c1e3a8eacb)

- `create index idx_auction_is_deleted_closing_time_id_desc on auction(is_deleted, closing_time, id desc);`
    - 인덱스 적용 전
    ![image](https://github.com/woowacourse-teams/2023-3-ddang/assets/96688810/d1f5e281-857f-489d-9eef-9943fc68648c)
    - 인덱스 적용 후  
    ![image](https://github.com/woowacourse-teams/2023-3-ddang/assets/96688810/192f8fc6-810f-48e9-b28c-0fc294ff51a3)

- `create fulltext index idx_auction_fulltext on auction(title);`
    - 인덱스 적용 전
    ![image](https://github.com/woowacourse-teams/2023-3-ddang/assets/96688810/192f8fc6-810f-48e9-b28c-0fc294ff51a3)
    - 인덱스 적용 후
    ![image](https://github.com/woowacourse-teams/2023-3-ddang/assets/96688810/51b0afea-1b9e-4335-bebc-2a165917c85c)

- `create index idx_bid_bidder_id_auction_id on bid(bidder_id, auction_id);`
    - 인덱스 적용 전
    ![image](https://github.com/woowacourse-teams/2023-3-ddang/assets/96688810/35dfb05d-49de-4290-bc4e-868e6d5bf7af)
    - 인덱스 적용 후
    ![image](https://github.com/woowacourse-teams/2023-3-ddang/assets/96688810/091b413f-4018-426d-b19d-6cdfe042a5fe)
