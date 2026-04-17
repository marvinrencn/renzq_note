
curl 'http://localhost:5000/api/byteseer/v1/tenant/219' \
  -H 'Accept: */*' \
  -H 'Accept-Language: en,zh-CN;q=0.9,zh;q=0.8' \
  -H 'Connection: keep-alive' \
  -b $'tenant_id=219; jwt_token=eyJhbGciOiJSUzI1NiIsImtpZCI6IiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJwYWFzLnBhc3Nwb3J0LmF1dGgiLCJleHAiOjE3NzU2MzcyODQsImlhdCI6MTc3NTYzMzYyNCwidXNlcm5hbWUiOiJyZW56aGlxaWFuZy5tYXJ2aW4iLCJ0eXBlIjoicGVyc29uX2FjY291bnQiLCJyZWdpb24iOiJjbiIsInRydXN0ZWQiOnRydWUsInV1aWQiOiIzNTMzMmViZi1iMmZjLTRjODItYmFmMi1mMDljZTY2M2U4OGQiLCJzaXRlIjoib25saW5lIiwiYnl0ZWNsb3VkX3RlbmFudF9pZCI6ImJ5dGVkYW5jZSIsImJ5dGVjbG91ZF90ZW5hbnRfaWRfb3JnIjoiYnl0ZWRhbmNlIiwic2NvcGUiOiJieXRlZGFuY2UiLCJzZXF1ZW5jZSI6IlJEIiwib3JnYW5pemF0aW9uIjoiRGF0YS3ln7rnoYDorr7mlr0t5pyN5Yqh5ZmoLVNURS3ns7vnu5_lj6_nlKjmgKfkuI7mgKfog73lt6XnqIsiLCJ3b3JrX2NvdW50cnkiOiJDSE4iLCJsb2NhdGlvbiI6IkNOIiwiYXZhdGFyX3VybCI6Imh0dHBzOi8vczEtaW1maWxlLmZlaXNodWNkbi5jb20vc3RhdGljLXJlc291cmNlL3YxL3YzXzAwdnBfYjM2MTA2ODAtMWY5OS00YjI3LWI3NDYtYWNiMDdmNjM4MTRnfj9pbWFnZV9zaXplPW5vb3BcdTAwMjZjdXRfdHlwZT1cdTAwMjZxdWFsaXR5PVx1MDAyNmZvcm1hdD1wbmdcdTAwMjZzdGlja2VyX2Zvcm1hdD0ud2VicCIsImVtYWlsIjoicmVuemhpcWlhbmcubWFydmluQGJ5dGVkYW5jZS5jb20iLCJlbXBsb3llZV9pZCI6MjY4MjM4MSwibmV3X2VtcGxveWVlX2lkIjoyNjgyMzgxfQ.dnswGimzu__xR_D-WXi3Q0ZRTy_22GBUbQW4GpTKUKY1Yx76AmIKljGPvGegkSbrSPjSfXFFNouFAbdhIuhbS3nIwzRaZ3HBRjVTX7OzMDjza5gc3o6xnAQ0Uxnl1PhZWHqOqKmpI5GUvsnrmtUyWCj5sAfydd0IILWoxd4KmUk; user_id=35332ebf-b2fc-4c82-baf2-f09ce663e88d; user_name=renzhiqiang.marvin; user_email=renzhiqiang.marvin@bytedance.com; user_avatar=https://s1-imfile.feishucdn.com/static-resource/v1/v3_00vp_b3610680-1f99-4b27-b746-acb07f63814g~?image_size=noop&cut_type=&quality=&format=png&sticker_format=.webp; user_organization=Data-åŸºç¡€è®¾æ–½-æœ\u008dåŠ¡å™¨-STE-ç³»ç»Ÿå\u008f¯ç”¨æ€§ä¸Žæ€§èƒ½å·¥ç¨‹' \
  -H 'Referer: http://localhost:3000/blank?tenant_id=219&agent_id=241' \
  -H 'Sec-Fetch-Dest: empty' \
  -H 'Sec-Fetch-Mode: cors' \
  -H 'Sec-Fetch-Site: same-origin' \
  -H 'Tenant-Id: 219' \
  -H 'User-Agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/147.0.0.0 Safari/537.36' \
  -H 'X-Jwt-Token: eyJhbGciOiJSUzI1NiIsImtpZCI6IiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJwYWFzLnBhc3Nwb3J0LmF1dGgiLCJleHAiOjE3NzU2MzcyODQsImlhdCI6MTc3NTYzMzYyNCwidXNlcm5hbWUiOiJyZW56aGlxaWFuZy5tYXJ2aW4iLCJ0eXBlIjoicGVyc29uX2FjY291bnQiLCJyZWdpb24iOiJjbiIsInRydXN0ZWQiOnRydWUsInV1aWQiOiIzNTMzMmViZi1iMmZjLTRjODItYmFmMi1mMDljZTY2M2U4OGQiLCJzaXRlIjoib25saW5lIiwiYnl0ZWNsb3VkX3RlbmFudF9pZCI6ImJ5dGVkYW5jZSIsImJ5dGVjbG91ZF90ZW5hbnRfaWRfb3JnIjoiYnl0ZWRhbmNlIiwic2NvcGUiOiJieXRlZGFuY2UiLCJzZXF1ZW5jZSI6IlJEIiwib3JnYW5pemF0aW9uIjoiRGF0YS3ln7rnoYDorr7mlr0t5pyN5Yqh5ZmoLVNURS3ns7vnu5_lj6_nlKjmgKfkuI7mgKfog73lt6XnqIsiLCJ3b3JrX2NvdW50cnkiOiJDSE4iLCJsb2NhdGlvbiI6IkNOIiwiYXZhdGFyX3VybCI6Imh0dHBzOi8vczEtaW1maWxlLmZlaXNodWNkbi5jb20vc3RhdGljLXJlc291cmNlL3YxL3YzXzAwdnBfYjM2MTA2ODAtMWY5OS00YjI3LWI3NDYtYWNiMDdmNjM4MTRnfj9pbWFnZV9zaXplPW5vb3BcdTAwMjZjdXRfdHlwZT1cdTAwMjZxdWFsaXR5PVx1MDAyNmZvcm1hdD1wbmdcdTAwMjZzdGlja2VyX2Zvcm1hdD0ud2VicCIsImVtYWlsIjoicmVuemhpcWlhbmcubWFydmluQGJ5dGVkYW5jZS5jb20iLCJlbXBsb3llZV9pZCI6MjY4MjM4MSwibmV3X2VtcGxveWVlX2lkIjoyNjgyMzgxfQ.dnswGimzu__xR_D-WXi3Q0ZRTy_22GBUbQW4GpTKUKY1Yx76AmIKljGPvGegkSbrSPjSfXFFNouFAbdhIuhbS3nIwzRaZ3HBRjVTX7OzMDjza5gc3o6xnAQ0Uxnl1PhZWHqOqKmpI5GUvsnrmtUyWCj5sAfydd0IILWoxd4KmUk' \
  -H 'sec-ch-ua: "Google Chrome";v="147", "Not.A/Brand";v="8", "Chromium";v="147"' \
  -H 'sec-ch-ua-mobile: ?0' \
  -H 'sec-ch-ua-platform: "macOS"'






curl 'https://byteseer.bytedance.net/api/byteseer/v1/tenant/219' \
  -H 'Accept: */*' \
  -H 'Accept-Language: en,zh-CN;q=0.9,zh;q=0.8' \
  -H 'Connection: keep-alive' \
  -b $'tenant_id=219; jwt_token=eyJhbGciOiJSUzI1NiIsImtpZCI6IiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJwYWFzLnBhc3Nwb3J0LmF1dGgiLCJleHAiOjE3NzU2MzcyODQsImlhdCI6MTc3NTYzMzYyNCwidXNlcm5hbWUiOiJyZW56aGlxaWFuZy5tYXJ2aW4iLCJ0eXBlIjoicGVyc29uX2FjY291bnQiLCJyZWdpb24iOiJjbiIsInRydXN0ZWQiOnRydWUsInV1aWQiOiIzNTMzMmViZi1iMmZjLTRjODItYmFmMi1mMDljZTY2M2U4OGQiLCJzaXRlIjoib25saW5lIiwiYnl0ZWNsb3VkX3RlbmFudF9pZCI6ImJ5dGVkYW5jZSIsImJ5dGVjbG91ZF90ZW5hbnRfaWRfb3JnIjoiYnl0ZWRhbmNlIiwic2NvcGUiOiJieXRlZGFuY2UiLCJzZXF1ZW5jZSI6IlJEIiwib3JnYW5pemF0aW9uIjoiRGF0YS3ln7rnoYDorr7mlr0t5pyN5Yqh5ZmoLVNURS3ns7vnu5_lj6_nlKjmgKfkuI7mgKfog73lt6XnqIsiLCJ3b3JrX2NvdW50cnkiOiJDSE4iLCJsb2NhdGlvbiI6IkNOIiwiYXZhdGFyX3VybCI6Imh0dHBzOi8vczEtaW1maWxlLmZlaXNodWNkbi5jb20vc3RhdGljLXJlc291cmNlL3YxL3YzXzAwdnBfYjM2MTA2ODAtMWY5OS00YjI3LWI3NDYtYWNiMDdmNjM4MTRnfj9pbWFnZV9zaXplPW5vb3BcdTAwMjZjdXRfdHlwZT1cdTAwMjZxdWFsaXR5PVx1MDAyNmZvcm1hdD1wbmdcdTAwMjZzdGlja2VyX2Zvcm1hdD0ud2VicCIsImVtYWlsIjoicmVuemhpcWlhbmcubWFydmluQGJ5dGVkYW5jZS5jb20iLCJlbXBsb3llZV9pZCI6MjY4MjM4MSwibmV3X2VtcGxveWVlX2lkIjoyNjgyMzgxfQ.dnswGimzu__xR_D-WXi3Q0ZRTy_22GBUbQW4GpTKUKY1Yx76AmIKljGPvGegkSbrSPjSfXFFNouFAbdhIuhbS3nIwzRaZ3HBRjVTX7OzMDjza5gc3o6xnAQ0Uxnl1PhZWHqOqKmpI5GUvsnrmtUyWCj5sAfydd0IILWoxd4KmUk; user_id=35332ebf-b2fc-4c82-baf2-f09ce663e88d; user_name=renzhiqiang.marvin; user_email=renzhiqiang.marvin@bytedance.com; user_avatar=https://s1-imfile.feishucdn.com/static-resource/v1/v3_00vp_b3610680-1f99-4b27-b746-acb07f63814g~?image_size=noop&cut_type=&quality=&format=png&sticker_format=.webp; user_organization=Data-åŸºç¡€è®¾æ–½-æœ\u008dåŠ¡å™¨-STE-ç³»ç»Ÿå\u008f¯ç”¨æ€§ä¸Žæ€§èƒ½å·¥ç¨‹' \
  -H 'Referer: http://localhost:3000/blank?tenant_id=219&agent_id=241' \
  -H 'Sec-Fetch-Dest: empty' \
  -H 'Sec-Fetch-Mode: cors' \
  -H 'Sec-Fetch-Site: same-origin' \
  -H 'Tenant-Id: 219' \
  -H 'User-Agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/147.0.0.0 Safari/537.36' \
  -H 'X-Jwt-Token: eyJhbGciOiJSUzI1NiIsImtpZCI6IiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJwYWFzLnBhc3Nwb3J0LmF1dGgiLCJleHAiOjE3NzU2MzcyODQsImlhdCI6MTc3NTYzMzYyNCwidXNlcm5hbWUiOiJyZW56aGlxaWFuZy5tYXJ2aW4iLCJ0eXBlIjoicGVyc29uX2FjY291bnQiLCJyZWdpb24iOiJjbiIsInRydXN0ZWQiOnRydWUsInV1aWQiOiIzNTMzMmViZi1iMmZjLTRjODItYmFmMi1mMDljZTY2M2U4OGQiLCJzaXRlIjoib25saW5lIiwiYnl0ZWNsb3VkX3RlbmFudF9pZCI6ImJ5dGVkYW5jZSIsImJ5dGVjbG91ZF90ZW5hbnRfaWRfb3JnIjoiYnl0ZWRhbmNlIiwic2NvcGUiOiJieXRlZGFuY2UiLCJzZXF1ZW5jZSI6IlJEIiwib3JnYW5pemF0aW9uIjoiRGF0YS3ln7rnoYDorr7mlr0t5pyN5Yqh5ZmoLVNURS3ns7vnu5_lj6_nlKjmgKfkuI7mgKfog73lt6XnqIsiLCJ3b3JrX2NvdW50cnkiOiJDSE4iLCJsb2NhdGlvbiI6IkNOIiwiYXZhdGFyX3VybCI6Imh0dHBzOi8vczEtaW1maWxlLmZlaXNodWNkbi5jb20vc3RhdGljLXJlc291cmNlL3YxL3YzXzAwdnBfYjM2MTA2ODAtMWY5OS00YjI3LWI3NDYtYWNiMDdmNjM4MTRnfj9pbWFnZV9zaXplPW5vb3BcdTAwMjZjdXRfdHlwZT1cdTAwMjZxdWFsaXR5PVx1MDAyNmZvcm1hdD1wbmdcdTAwMjZzdGlja2VyX2Zvcm1hdD0ud2VicCIsImVtYWlsIjoicmVuemhpcWlhbmcubWFydmluQGJ5dGVkYW5jZS5jb20iLCJlbXBsb3llZV9pZCI6MjY4MjM4MSwibmV3X2VtcGxveWVlX2lkIjoyNjgyMzgxfQ.dnswGimzu__xR_D-WXi3Q0ZRTy_22GBUbQW4GpTKUKY1Yx76AmIKljGPvGegkSbrSPjSfXFFNouFAbdhIuhbS3nIwzRaZ3HBRjVTX7OzMDjza5gc3o6xnAQ0Uxnl1PhZWHqOqKmpI5GUvsnrmtUyWCj5sAfydd0IILWoxd4KmUk' \
  -H 'sec-ch-ua: "Google Chrome";v="147", "Not.A/Brand";v="8", "Chromium";v="147"' \
  -H 'sec-ch-ua-mobile: ?0' \
  -H 'sec-ch-ua-platform: "macOS"'



curl 'https://byteseer-ver.byted.org/api/byteseer/sop/tree' \
  -H 'Accept: */*' \
  -H 'Accept-Language: en,zh-CN;q=0.9,zh;q=0.8' \
  -H 'Authorization: c2RwX29uY2FsbDo1Y2VlMGU4Yi02Y2VkLTQ2NjktYTFlMC1mNmIwZjFjYWJlYjk' \
  -H 'Connection: keep-alive' \
  -H 'Content-Type: application/json' \
  -b $'tenant_id=219; tenant_token=c2RwX29uY2FsbDo1Y2VlMGU4Yi02Y2VkLTQ2NjktYTFlMC1mNmIwZjFjYWJlYjk=; __next_hmr_refresh_hash__=68; jwt_token=eyJhbGciOiJSUzI1NiIsImtpZCI6IiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJwYWFzLnBhc3Nwb3J0LmF1dGgiLCJleHAiOjE3NzU3MDgxNjYsImlhdCI6MTc3NTcwNDUwNiwidXNlcm5hbWUiOiJyZW56aGlxaWFuZy5tYXJ2aW4iLCJ0eXBlIjoicGVyc29uX2FjY291bnQiLCJyZWdpb24iOiJjbiIsInRydXN0ZWQiOnRydWUsInV1aWQiOiI4MTYwZWUyNy05OGU2LTQ4MjctYWY3ZS01MGI4OTFkNzJiMGYiLCJzaXRlIjoib25saW5lIiwiYnl0ZWNsb3VkX3RlbmFudF9pZCI6ImJ5dGVkYW5jZSIsImJ5dGVjbG91ZF90ZW5hbnRfaWRfb3JnIjoiYnl0ZWRhbmNlIiwic2NvcGUiOiJieXRlZGFuY2UiLCJzZXF1ZW5jZSI6IlJEIiwib3JnYW5pemF0aW9uIjoiRGF0YS3ln7rnoYDorr7mlr0t5pyN5Yqh5ZmoLVNURS3ns7vnu5_lj6_nlKjmgKfkuI7mgKfog73lt6XnqIsiLCJ3b3JrX2NvdW50cnkiOiJDSE4iLCJsb2NhdGlvbiI6IkNOIiwiYXZhdGFyX3VybCI6Imh0dHBzOi8vczEtaW1maWxlLmZlaXNodWNkbi5jb20vc3RhdGljLXJlc291cmNlL3YxL3YzXzAwdnBfYjM2MTA2ODAtMWY5OS00YjI3LWI3NDYtYWNiMDdmNjM4MTRnfj9pbWFnZV9zaXplPW5vb3BcdTAwMjZjdXRfdHlwZT1cdTAwMjZxdWFsaXR5PVx1MDAyNmZvcm1hdD1wbmdcdTAwMjZzdGlja2VyX2Zvcm1hdD0ud2VicCIsImVtYWlsIjoicmVuemhpcWlhbmcubWFydmluQGJ5dGVkYW5jZS5jb20iLCJlbXBsb3llZV9pZCI6MjY4MjM4MSwibmV3X2VtcGxveWVlX2lkIjoyNjgyMzgxfQ.UWJsEZH_JRITs6TLGExt-FZ_bcDiG-5K2h6-EzvjKiZYDlLDqgYyrdpnzH6Vtk1b8ME7Qe3HLGXSiYn4EzQscmsGOf1qjgsFDFdIv22wIRYs32MsqiZ4_K8XYVpcnbDJ4IcmuMGF0QYxso5z82wQYk3cBaymKFUDDzyT-dCYcIo; user_id=8160ee27-98e6-4827-af7e-50b891d72b0f; user_name=renzhiqiang.marvin; user_email=renzhiqiang.marvin@bytedance.com; user_avatar=https://s1-imfile.feishucdn.com/static-resource/v1/v3_00vp_b3610680-1f99-4b27-b746-acb07f63814g~?image_size=noop&cut_type=&quality=&format=png&sticker_format=.webp; user_organization=Data-åŸºç¡€è®¾æ–½-æœ\u008dåŠ¡å™¨-STE-ç³»ç»Ÿå\u008f¯ç”¨æ€§ä¸Žæ€§èƒ½å·¥ç¨‹' \
  -H 'Referer: http://localhost:3000/sop-mgr?tenant_id=219' \
  -H 'Sec-Fetch-Dest: empty' \
  -H 'Sec-Fetch-Mode: cors' \
  -H 'Sec-Fetch-Site: same-origin' \
  -H 'Tenant-Id: 219' \
  -H 'User-Agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/147.0.0.0 Safari/537.36' \
  -H 'X-Jwt-Token: eyJhbGciOiJSUzI1NiIsImtpZCI6IiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJwYWFzLnBhc3Nwb3J0LmF1dGgiLCJleHAiOjE3NzU3MDgxNjYsImlhdCI6MTc3NTcwNDUwNiwidXNlcm5hbWUiOiJyZW56aGlxaWFuZy5tYXJ2aW4iLCJ0eXBlIjoicGVyc29uX2FjY291bnQiLCJyZWdpb24iOiJjbiIsInRydXN0ZWQiOnRydWUsInV1aWQiOiI4MTYwZWUyNy05OGU2LTQ4MjctYWY3ZS01MGI4OTFkNzJiMGYiLCJzaXRlIjoib25saW5lIiwiYnl0ZWNsb3VkX3RlbmFudF9pZCI6ImJ5dGVkYW5jZSIsImJ5dGVjbG91ZF90ZW5hbnRfaWRfb3JnIjoiYnl0ZWRhbmNlIiwic2NvcGUiOiJieXRlZGFuY2UiLCJzZXF1ZW5jZSI6IlJEIiwib3JnYW5pemF0aW9uIjoiRGF0YS3ln7rnoYDorr7mlr0t5pyN5Yqh5ZmoLVNURS3ns7vnu5_lj6_nlKjmgKfkuI7mgKfog73lt6XnqIsiLCJ3b3JrX2NvdW50cnkiOiJDSE4iLCJsb2NhdGlvbiI6IkNOIiwiYXZhdGFyX3VybCI6Imh0dHBzOi8vczEtaW1maWxlLmZlaXNodWNkbi5jb20vc3RhdGljLXJlc291cmNlL3YxL3YzXzAwdnBfYjM2MTA2ODAtMWY5OS00YjI3LWI3NDYtYWNiMDdmNjM4MTRnfj9pbWFnZV9zaXplPW5vb3BcdTAwMjZjdXRfdHlwZT1cdTAwMjZxdWFsaXR5PVx1MDAyNmZvcm1hdD1wbmdcdTAwMjZzdGlja2VyX2Zvcm1hdD0ud2VicCIsImVtYWlsIjoicmVuemhpcWlhbmcubWFydmluQGJ5dGVkYW5jZS5jb20iLCJlbXBsb3llZV9pZCI6MjY4MjM4MSwibmV3X2VtcGxveWVlX2lkIjoyNjgyMzgxfQ.UWJsEZH_JRITs6TLGExt-FZ_bcDiG-5K2h6-EzvjKiZYDlLDqgYyrdpnzH6Vtk1b8ME7Qe3HLGXSiYn4EzQscmsGOf1qjgsFDFdIv22wIRYs32MsqiZ4_K8XYVpcnbDJ4IcmuMGF0QYxso5z82wQYk3cBaymKFUDDzyT-dCYcIo' \
  -H 'sec-ch-ua: "Google Chrome";v="147", "Not.A/Brand";v="8", "Chromium";v="147"' \
  -H 'sec-ch-ua-mobile: ?0' \
  -H 'sec-ch-ua-platform: "macOS"'



```
-- union all

-- (

-- SELECT

-- chassis_serial,

-- cpu_numa,

-- city,

-- ipv4,

-- ip,

-- parent1_name_list,

-- asset_tag_fru,

-- cpu_socket,

-- hostname,

-- timestamp,

-- idc_region_name,

-- model,

-- bmc_firmware_version,

-- v_asset_no,

-- use_state,

-- path_list,

-- disk_total,

-- asset_tag,

-- kernel_release,

-- rack_id,

-- idc_region,

-- cpu_overview,

-- os_name,

-- owners_list,

-- rack_col,

-- country,

-- cloud_region,

-- bios_revision,

-- building,

-- health_state,

-- sn,

-- parent2_name_list,

-- cpu_core,

-- board_serial,

-- vdc,

-- cpu_model,

-- psm_name_list,

-- nettype,

-- idc,

-- nic_count,

-- idc_name,

-- cmdb_created_at,

-- cpu_vendor,

-- ipv6,

-- netarea,

-- rack,

-- gpu_count,

-- os_release,

-- cpu_thread_per_core,

-- nics_speed,

-- arch,

-- board_serial_fru,

-- bios_version,

-- iptables_version,

-- idc_kind,

-- region,

-- kernel_version,

-- category,

-- rack_row,

-- asset_state,

-- rack_name,

-- disk_count,

-- ssd_count,

-- room,

-- manufacturer,

-- vendor,

-- mem_overview,

-- service_id_list,

-- os_vendor,

-- bios_release_date,

-- parent3_name_list,

-- sn_fru,

-- mem_size,

-- cpu_microcode,

-- heartbeat,

-- product,

-- primary_mem_size,

-- primary_mem_type,

-- `date`,

-- 'euttp' as global_region

-- FROM

-- ste_data.dim_host_info_df_euttp

-- WHERE

-- -- p_date=date_format(date_sub(current_date(), 1), 'yyyyMMdd')

-- p_date='20260120'

-- )
```