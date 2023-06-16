`find . -name '*.ts' -exec grep -n '\.query' \{\} /dev/null \;`

```
./app/node/src/routes/match-groups/repository.ts:10:  const [rows] = await pool.query<RowDataPacket[]>(
./app/node/src/routes/match-groups/repository.ts:20:  const [matchGroupIdRows] = await pool.query<RowDataPacket[]>(
./app/node/src/routes/match-groups/repository.ts:28:  const [userIdRows] = await pool.query<RowDataPacket[]>(
./app/node/src/routes/match-groups/repository.ts:37:  await pool.query<RowDataPacket[]>(
./app/node/src/routes/match-groups/repository.ts:50:    await pool.query<RowDataPacket[]>(
./app/node/src/routes/match-groups/repository.ts:66:  const [matchGroup] = await pool.query<RowDataPacket[]>(query, [matchGroupId]);
./app/node/src/routes/match-groups/repository.ts:71:  const [matchGroupMemberIdRows] = await pool.query<RowDataPacket[]>(
./app/node/src/routes/match-groups/repository.ts:93:  const [matchGroupIds] = await pool.query<RowDataPacket[]>(
./app/node/src/routes/match-groups/match-group.controller.test.ts:424:      .query({
./app/node/src/routes/match-groups/match-group.controller.test.ts:480:      .query({
./app/node/src/routes/match-groups/match-group.controller.test.ts:542:      .query({ status: "open" });
./app/node/src/routes/match-groups/controller.ts:232:      const status = req.query.status === "open" ? "open" : "all";
./app/node/src/routes/match-groups/controller.ts:233:      let limit = Math.trunc(Number(req.query.limit));
./app/node/src/routes/match-groups/controller.ts:238:      let offset = Math.trunc(Number(req.query.offset));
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
./app/node/src/routes/users/repository.ts:14:  const [user] = await pool.query<RowDataPacket[]>(
./app/node/src/routes/users/repository.ts:32:  const [userRows] = await pool.query<RowDataPacket[]>(query, [limit, offset]);
./app/node/src/routes/users/repository.ts:34:    const [officeRows] = await pool.query<RowDataPacket[]>(
./app/node/src/routes/users/repository.ts:38:    const [fileRows] = await pool.query<RowDataPacket[]>(
./app/node/src/routes/users/repository.ts:53:  const [user] = await pool.query<RowDataPacket[]>(
./app/node/src/routes/users/repository.ts:61:  const [office] = await pool.query<RowDataPacket[]>(
./app/node/src/routes/users/repository.ts:65:  const [file] = await pool.query<RowDataPacket[]>(
./app/node/src/routes/users/repository.ts:86:    const [userRows] = await pool.query<RowDataPacket[]>(
./app/node/src/routes/users/repository.ts:94:    const [officeRows] = await pool.query<RowDataPacket[]>(
./app/node/src/routes/users/repository.ts:98:    const [fileRows] = await pool.query<RowDataPacket[]>(
./app/node/src/routes/users/repository.ts:113:  const [rows] = await pool.query<RowDataPacket[]>(
./app/node/src/routes/users/repository.ts:123:  const [rows] = await pool.query<RowDataPacket[]>(
./app/node/src/routes/users/repository.ts:133:  const [rows] = await pool.query<RowDataPacket[]>(
./app/node/src/routes/users/repository.ts:145:  const [departmentIdRows] = await pool.query<RowDataPacket[]>(
./app/node/src/routes/users/repository.ts:156:  const [userIdRows] = await pool.query<RowDataPacket[]>(
./app/node/src/routes/users/repository.ts:168:  const [roleIdRows] = await pool.query<RowDataPacket[]>(
./app/node/src/routes/users/repository.ts:177:  const [userIdRows] = await pool.query<RowDataPacket[]>(
./app/node/src/routes/users/repository.ts:189:  const [officeIdRows] = await pool.query<RowDataPacket[]>(
./app/node/src/routes/users/repository.ts:198:  const [userIdRows] = await pool.query<RowDataPacket[]>(
./app/node/src/routes/users/repository.ts:210:  const [skillIdRows] = await pool.query<RowDataPacket[]>(
./app/node/src/routes/users/repository.ts:219:  const [userIdRows] = await pool.query<RowDataPacket[]>(
./app/node/src/routes/users/repository.ts:229:  const [rows] = await pool.query<RowDataPacket[]>(
./app/node/src/routes/users/repository.ts:243:    [userRows] = await pool.query<RowDataPacket[]>(
./app/node/src/routes/users/repository.ts:247:    [userRows] = await pool.query<RowDataPacket[]>(
./app/node/src/routes/users/repository.ts:254:  const [officeNameRow] = await pool.query<RowDataPacket[]>(
./app/node/src/routes/users/repository.ts:258:  const [fileNameRow] = await pool.query<RowDataPacket[]>(
./app/node/src/routes/users/repository.ts:262:  const [departmentNameRow] = await pool.query<RowDataPacket[]>(
./app/node/src/routes/users/repository.ts:266:  const [skillNameRows] = await pool.query<RowDataPacket[]>(
./app/node/src/routes/users/controller.ts:55:    let limit = Math.trunc(Number(req.query.limit));
./app/node/src/routes/users/controller.ts:60:    let offset = Math.trunc(Number(req.query.offset));
./app/node/src/routes/users/controller.ts:83:    const keyword = req.query.q;
./app/node/src/routes/users/controller.ts:105:    if (typeof req.query.target === "string") {
./app/node/src/routes/users/controller.ts:106:      targets.push(req.query.target as string);
./app/node/src/routes/users/controller.ts:107:    } else if (Array.isArray(req.query.target)) {
./app/node/src/routes/users/controller.ts:108:      targets = req.query.target as string[];
./app/node/src/routes/users/controller.ts:127:    let limit = Math.trunc(Number(req.query.limit));
./app/node/src/routes/users/controller.ts:132:    let offset = Math.trunc(Number(req.query.offset));
./app/node/src/routes/files/repository.ts:8:  const [file] = await pool.query<RowDataPacket[]>(
./app/node/src/routes/session/repository.ts:9:  const [session] = await pool.query<RowDataPacket[]>(
./app/node/src/routes/session/repository.ts:29:  await pool.query(
./app/node/src/routes/session/repository.ts:38:  const [session] = await pool.query<RowDataPacket[]>(
./app/node/src/routes/session/repository.ts:54:  await pool.query("DELETE FROM session WHERE linked_user_id = ?", [userId]);
./benchmarker/src/getUserIcon.test.ts:15:    const [userIconIdRow] = await pool.query<RowDataPacket[]>(
./benchmarker/src/getUserIcon.test.ts:18:    const [fileNameRow] = await pool.query<RowDataPacket[]>(
./benchmarker/src/login.test.ts:9:  await pool.query(
./benchmarker/src/login.test.ts:31:    const [userIdRow] = await pool.query<RowDataPacket[]>(
./benchmarker/src/login.test.ts:35:    const [sessionRow] = await pool.query<RowDataPacket[]>(
./benchmarker/src/e2e.ts:48:    const [row] = await pool.query<RowDataPacket[]>(
./benchmarker/src/e2e.ts:101:    const [row] = await pool.query<RowDataPacket[]>(
./benchmarker/src/e2e.ts:196:  const [matchGroupIdRows] = await pool.query<RowDataPacket[]>(
./benchmarker/src/e2e.ts:204:  const [userIdRows] = await pool.query<RowDataPacket[]>(
./benchmarker/src/e2e.ts:249:    const [row] = await pool.query<RowDataPacket[]>(
./benchmarker/src/e2e.ts:285:    const [row] = await pool.query<RowDataPacket[]>(
./benchmarker/src/createMatchGroup.test.ts:15:  await pool.query(
./benchmarker/src/createMatchGroup.test.ts:18:  await pool.query(`DELETE FROM match_group WHERE match_group_name = "test"`);
```