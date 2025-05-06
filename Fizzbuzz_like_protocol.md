# 拡張FizzBuzzを用いた進化論的実験プロトコル

## 1. 目的
拡張FizzBuzzをフレームワークとして、遺伝的多様性モデルを構築し、進化論的プロセスをシミュレートする。CRISPR増幅、マルチローカス選択、並列アルゴリズム、高スループットスクリーニング、エージェントベースモデルを統合し、遺伝子型の進化動態を評価する。

## 2. モデル概要
- **集団**：N個の個体、各個体はL個の遺伝子座を持つ。
- **遺伝子型**：各遺伝子座は{0, 1}（野生型/変異型）で表現。
- **適応度**：FizzBuzzルールに基づく（後述）。
- **進化プロセス**：
  1. 突然変異（CRISPR編集またはランダム）。
  2. 適応度評価（高スループットスクリーニング）。
  3. 選択と再生（エージェントベースの相互作用）。
- **並列化**：計算を複数スレッド/プロセスに分割。

## 3. 拡張FizzBuzzルール
FizzBuzzを進化モデルに適用：
- **入力**：個体の遺伝子型（例：{0, 1, 1, 0}）。
- **ルール**：
  - 遺伝子座iが1の場合、「Fizz」（適応度+1.0）。
  - 遺伝子座の1の合計がL/2を超える場合、「Buzz」（適応度+2.0）。
  - CRISPR編集済み遺伝子座が特定パターン（例：連続3座で1）の場合、「FizzBuzz」（適応度+3.0）。
- **出力**：適応度スコア。

## 4. 実験プロトコル

### 4.1 初期化
- **集団生成**：N=1000個の個体、各個体はL=10の遺伝子座を持つ。遺伝子座は{0, 1}をランダムに割り当て。
- **パラメータ**：
  - CRISPR編集確率：p_crispr = 0.01。
  - 突然変異確率：p_mut = 0.001。
  - 世代数：G = 100。
  - 選択率：上位50%の個体を次世代に残す。

### 4.2 進化ステップ
1. **CRISPR編集**：
   - 各個体の各遺伝子座に対し、確率p_crisprで0を1に変更。
   - 編集は並列処理で効率化。
2. **突然変異**：
   - 各遺伝子座に対し、確率p_mutで{0, 1}を反転。
3. **適応度評価**：
   - FizzBuzzルールに基づき適応度を計算。
   - エージェントベースモデルとして、近隣個体の適応度を0.1倍加算（相互作用）。
   - 高スループットスクリーニング：適応度分布を分析。
4. **選択**：
   - 適応度上位50%の個体を選び、遺伝子型を次世代にコピー。
   - 残りの50%は上位個体からランダムに複製。
5. **並列処理**：
   - 個体ごとの計算をスレッド/プロセスに分割（FORTRAN: OpenMP, C++: std::thread）。

### 4.3 終了条件
- G=100世代終了、または適応度の平均が収束（例：変動が0.01未満）。

### 4.4 出力
- 各世代の適応度平均と分散。
- 最終集団の遺伝子型分布。
- 高スループットスクリーニング結果：適応度上位10%の遺伝子型。

## 5. 実装

### 5.1 FORTRAN実装
FORTRANは集団遺伝学シミュレーションと並列処理に使用。OpenMPで並列化。

```fortran
program evolve_fizzbuzz
  use omp_lib
  implicit none
  integer, parameter :: N = 1000  ! 個体数
  integer, parameter :: L = 10    ! 遺伝子座数
  integer, parameter :: G = 100   ! 世代数
  integer :: pop(N, L)           ! 集団（遺伝子型）
  real :: fitness(N)             ! 適応度
  real :: p_crispr = 0.01        ! CRISPR編集確率
  real :: p_mut = 0.001          ! 突然変異確率
  integer :: i, j, gen
  real :: rand

  ! 乱数初期化
  call random_seed()

  ! 初期集団生成
  do i = 1, N
    do j = 1, L
      call random_number(rand)
      pop(i, j) = merge(1, 0, rand > 0.5)
    end do
  end do

  ! 進化ループ
  do gen = 1, G
    ! 並列処理
    !$omp parallel do private(i, j, rand)
    do i = 1, N
      ! CRISPR編集
      do j = 1, L
        call random_number(rand)
        if (rand < p_crispr) pop(i, j) = 1
      end do
      ! 突然変異
      do j = 1, L
        call random_number(rand)
        if (rand < p_mut) pop(i, j) = 1 - pop(i, j)
      end do
      ! 適応度計算（FizzBuzzルール）
      fitness(i) = 0.0
      do j = 1, L
        if (pop(i, j) == 1) fitness(i) = fitness(i) + 1.0  ! Fizz
      end do
      if (sum(pop(i, :)) > L/2) fitness(i) = fitness(i) + 2.0  ! Buzz
      ! FizzBuzz: 連続3座が1
      do j = 1, L-2
        if (pop(i, j) == 1 .and. pop(i, j+1) == 1 .and. pop(i, j+2) == 1) then
          fitness(i) = fitness(i) + 3.0
        end if
      end do
      ! 近隣相互作用（簡略化）
      fitness(i) = fitness(i) + fitness(mod(i, N) + 1) * 0.1
    end do
    !$omp end parallel do

    ! 選択
    call selection(pop, fitness, N, L)
  end do

  ! 結果出力
  print *, "Final population fitness: ", sum(fitness)/N
end program

subroutine selection(pop, fitness, N, L)
  integer :: pop(N, L), new_pop(N, L)
  real :: fitness(N)
  integer :: i, idx
  ! 適応度上位50%を選択
  do i = 1, N/2
    idx = maxloc(fitness, 1)
    new_pop(i, :) = pop(idx, :)
    fitness(idx) = -1.0
  end do
  ! 残りをランダム複製
  do i = N/2 + 1, N
    new_pop(i, :) = new_pop(mod(i, N/2) + 1, :)
  end do
  pop = new_pop
end subroutine

```


### 5.2 C++実装

```cpp
#include <iostream>
#include <vector>
#include <random>
#include <thread>
#include <algorithm>
#include <numeric>

const int N = 1000; // 個体数
const int L = 10;   // 遺伝子座数
const int G = 100;  // 世代数
const double P_CRISPR = 0.01; // CRISPR編集確率
const double P_MUT = 0.001;   // 突然変異確率

std::random_device rd;
std::mt19937 gen(rd());
std::uniform_real_distribution<> dis(0.0, 1.0);

struct Agent {
    std::vector<int> genotype;
    double fitness;
    Agent() : genotype(L), fitness(0.0) {
        for (int& g : genotype) g = dis(gen) > 0.5 ? 1 : 0;
    }
};

void compute_fitness(std::vector<Agent>& pop, int start, int end) {
    for (int i = start; i < end; ++i) {
        // CRISPR編集
        for (int j = 0; j < L; ++j) {
            if (dis(gen) < P_CRISPR) pop[i].genotype[j] = 1;
        }
        // 突然変異
        for (int j = 0; j < L; ++j) {
            if (dis(gen) < P_MUT) pop[i].genotype[j] = 1 - pop[i].genotype[j];
        }
        // 適応度計算
        pop[i].fitness = 0.0;
        for (int g : pop[i].genotype) {
            if (g == 1) pop[i].fitness += 1.0; // Fizz
        }
        if (std::accumulate(pop[i].genotype.begin(), pop[i].genotype.end(), 0) > L/2) {
            pop[i].fitness += 2.0; // Buzz
        }
        for (int j = 0; j < L-2; ++j) {
            if (pop[i].genotype[j] == 1 && pop[i].genotype[j+1] == 1 && pop[i].genotype[j+2] == 1) {
                pop[i].fitness += 3.0; // FizzBuzz
            }
        }
        pop[i].fitness += pop[(i + 1) % N].fitness * 0.1; // 近隣相互作用
    }
}

void evolve(std::vector<Agent>& pop) {
    for (int gen = 0; gen < G; ++gen) {
        std::vector<std::thread> threads;
        int num_threads = std::thread::hardware_concurrency();
        int chunk = N / num_threads;
        for (int i = 0; i < num_threads; ++i) {
            int start = i * chunk;
            int end = (i == num_threads - 1) ? N : start + chunk;
            threads.emplace_back(compute_fitness, std::ref(pop), start, end);
        }
        for (auto& t : threads) t.join();

        std::vector<Agent> new_pop(N);
        std::sort(pop.begin(), pop.end(), [](const Agent& a, const Agent& b) {
            return a.fitness > b.fitness;
        });
        for (int i = 0; i < N/2; ++i) new_pop[i] = pop[i];
        for (int i = N/2; i < N; ++i) new_pop[i] = pop[i % (N/2)];
        pop = new_pop;
    }
}

int main() {
    std::vector<Agent> pop(N);
    evolve(pop);
    double avg_fitness = std::accumulate(pop.begin(), pop.end(), 0.0,
        [](double sum, const Agent& a) { return sum + a.fitness; }) / N;
    std::cout << "Final population fitness: " << avg_fitness << std::endl;
    return 0;
}

