`find . -name '*.ts' -exec grep -n '.query(' \{\} /dev/null \;`

```
./app/node/src/routes/match-groups/match-group.controller.test.ts:424:      .query({
./app/node/src/routes/match-groups/match-group.controller.test.ts:480:      .query({
./app/node/src/routes/match-groups/match-group.controller.test.ts:542:      .query({ status: "open" });
./app/node/src/routes/users/users.test.ts:105:    const res = await request(app).get("/api/v1/users").query({
./app/node/src/routes/users/users.test.ts:133:    const res = await request(app).get("/api/v1/users").query({
./app/node/src/routes/users/users.test.ts:150:    const res = await request(app).get("/api/v1/users").query({
./app/node/src/routes/users/users.test.ts:189:    const res = await request(app).get("/api/v1/users/search").query({
./app/node/src/routes/users/users.test.ts:202:    const res = await request(app).get("/api/v1/users/search").query({
./app/node/src/routes/users/users.test.ts:216:    const res = await request(app).get("/api/v1/users/search").query({
./app/node/src/routes/users/users.test.ts:232:    const res = await request(app).get("/api/v1/users/search").query({
./app/node/src/routes/users/users.test.ts:248:    const res = await request(app).get("/api/v1/users/search").query({
./app/node/src/routes/users/users.test.ts:267:      .query({
./app/node/src/routes/users/users.test.ts:278:    const res = await request(app).get("/api/v1/users/search").query({
./app/node/src/routes/users/users.test.ts:291:      .query({
./app/node/src/routes/users/users.test.ts:302:    const res = await request(app).get("/api/v1/users/search").query({
./app/node/src/routes/users/users.test.ts:317:    const res = await request(app).get("/api/v1/users/search").query({
./app/node/src/routes/session/repository.ts:29:  await pool.query(
./app/node/src/routes/session/repository.ts:54:  await pool.query("DELETE FROM session WHERE linked_user_id = ?", [userId]);
./benchmarker/src/login.test.ts:9:  await pool.query(
./benchmarker/src/createMatchGroup.test.ts:15:  await pool.query(
./benchmarker/src/createMatchGroup.test.ts:18:  await pool.query(`DELETE FROM match_group WHERE match_group_name = "test"`);
```