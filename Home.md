const bigList = [...Array(5000)].map((_, i) => {
      return {
        email: 'test@example.com',
        name: '深太郎',
        password: 'fwefwefwefwefw',
        authority: Authority.FIRST,
        hashedRefreshToken: 'fwefawefaw',
      };
    });

    const arraySplit = <T = object>(array: T[], n: number): T[][] =>
      array.reduce(
        (acc: T[][], c, i: number) =>
          i % n ? acc : [...acc, ...[array.slice(i, i + n)]],
        [],
      );

    const result = arraySplit(bigList, 5000);

    // console.log(result);

    setInterval(() => {
      const used = process.memoryUsage();
      const messages = [];
      for (const key in used) {
        messages.push(
          `${key}: ${Math.round((used[key] / 1024 / 1024) * 100) / 100} MB`,
        );
      }
      console.log(new Date(), messages.join(', '));
    }, 10 * 1000);

    for (const test of result) {
      const query = test.map((item) =>
        this.prisma.user.upsert({
          where: {
            id: 1,
          },
          update: item,
          create: item,
        }),
      );

      await this.prisma.$transaction([...query]).catch((error) => {
        console.log('厳しいね');
      });
    }

![img_0918](https://user-images.githubusercontent.com/63158122/218357997-7844d06d-b946-4cbf-b1d0-419246ff766e.png)
![img_0919](https://user-images.githubusercontent.com/63158122/218358011-a82b50a7-17b9-46ca-b517-93ba41b04adb.png)

生成されたコードは以下の通りです


describe("Test scenario", () => {
  it("submits form", () => {
    cy.get("[data-qa='button_testA']").click();
    cy.get("[data-qa='input_B']").type("テスト");
    cy.get("[data-qa='submit']").click();

    cy.wait(500); // APIリクエストの完了を待つためのタイムアウト

    cy.url().should("eq", "https://localhost/test/done");
    cy.wait(500);
    cy.request("https://test-test.example.com/test").its("status").should("equal", 200);
  });
});
