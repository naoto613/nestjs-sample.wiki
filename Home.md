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