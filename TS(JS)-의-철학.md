## C, C++ 의 철학
### 명령형 프로그래밍은, 시스템 자원의 효율적인 운용을 최우선으로 생각한다.

```
	let sum:number = 0
	for (let val:number = 1; val <= 100; val++)
	{
		sum += val; // 데이터 생성 + 가공
	}
	console.log(sum)
```

## JS 의 철학
### 선언형 프로그래밍은, 일괄된 문제 해결 구조에 더 집중한다. (범용성 있는 function 과 method 의 활용)

```
	let numbers: number[] = util.range(1, 100 + 1) // 데이터 생성
	console.log(util.fold(numbers, (result:number, value:number)=> result + value, 0))
```

- 두 구문 모두 ts 지만, 아래가 훨씬 ts 스럽다고 하겠다.