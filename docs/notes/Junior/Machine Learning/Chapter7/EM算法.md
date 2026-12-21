## 1. 为什么使用 EM 算法？

设 $X$ 为观测变量，$Z$ 为隐变量，$\Theta$ 为模型参数。

若完整数据 $X,Z$ 均已知，则可以直接进行极大似然估计：

$$ \hat{\Theta}=\arg\max_\Theta\ln P(X,Z\mid\Theta) $$

由于隐变量 $Z$ 未知，需要利用全概率公式将其边缘化，得到边际对数似然函数：

$$ \ell(\Theta)=\ln P(X\mid\Theta) =\ln\sum_zP(X,z\mid\Theta) $$

由于对数内部存在求和，而

$$ \ln(a+b)\neq\ln a+\ln b $$

导致模型参数往往相互耦合，难以直接求导求解。

因此，EM 算法利用 Jensen 不等式构造边际对数似然的下界，通过交替执行 E 步和 M 步，间接最大化原始目标函数。

## 2. Jensen 不等式构造下界

引入概率分布 $q(z)$，满足 $\sum_zq(z)=1$。

由 Jensen 不等式：

$$ \begin{aligned} \ell(\Theta) &=\ln\sum_zP(X,z\mid\Theta)\\ &=\ln\sum_zq(z)\frac{P(X,z\mid\Theta)}{q(z)}\\ &\geq\sum_zq(z)\ln\frac{P(X,z\mid\Theta)}{q(z)}\\ &=\sum_zq(z)\ln P(X,z\mid\Theta) -\sum_zq(z)\ln q(z) \end{aligned} $$

## 3. E 步（Expectation）

为保证原始对数似然单调不减，令 Jensen 不等式在当前参数 $\Theta^t$ 处取等号，则：

$$ \frac{P(X,z\mid\Theta^t)}{q(z)}=C $$

由归一化条件：

$$ C=\sum_zP(X,z\mid\Theta^t)=P(X\mid\Theta^t) $$

因此：

$$ q^t(z)=\frac{P(X,z\mid\Theta^t)}{P(X\mid\Theta^t)} =P(z\mid X,\Theta^t) $$

定义完整数据对数似然关于隐变量 $Z$ 的条件期望：

$$ \begin{aligned} Q(\Theta\mid\Theta^t) &=\mathbb E_{Z\mid X,\Theta^t} [\ln P(X,Z\mid\Theta)]\\ &=\sum_zq^t(z)\ln P(X,z\mid\Theta) \end{aligned} $$

当 $\Theta=\Theta^t$ 时：

$$ Q(\Theta^t\mid\Theta^t) =\sum_zq^t(z)\ln P(X,z\mid\Theta^t) $$

由于此时 Jensen 不等式取等号，故：

$$ \ell(\Theta^t) =Q(\Theta^t\mid\Theta^t) -\sum_zq^t(z)\ln q^t(z) $$

## 4. M 步（Maximization）

固定 $q^t(z)$，由于：

$$ \ell(\Theta)\geq Q(\Theta\mid\Theta^t) -\underbrace{\sum_zq^t(z)\ln q^t(z)}_{\text{与}\Theta\text{无关}} $$

因此最大化下界等价于最大化 $Q$ 函数：

$$ \Theta^{t+1} =\arg\max_\Theta Q(\Theta\mid\Theta^t) $$

故：

$$ Q(\Theta^{t+1}\mid\Theta^t) \geq Q(\Theta^t\mid\Theta^t) $$

## 5. 单调性与收敛性证明

为证明最大化 $Q$ 函数能够保证原始对数似然不下降，有：

$$ \begin{aligned} &\ln P(X\mid\Theta^{t+1})\\[4pt] \geq\;& Q(\Theta^{t+1}\mid\Theta^t) -\sum_zq^t(z)\ln q^t(z)\\[4pt] \geq\;& Q(\Theta^t\mid\Theta^t) -\sum_zq^t(z)\ln q^t(z)\\[4pt] =\;& \ln P(X\mid\Theta^t) \end{aligned} $$

- 第一个 $\geq$ 来自 Jensen 不等式。
- 第二个 $\geq$ 来自 M 步最大化 $Q$ 函数。
- 最后的 $=$ 来自 E 步选择后验分布使 Jensen 不等式取等号。

因此：

$$ \ln P(X\mid\Theta^{t+1}) \geq\ln P(X\mid\Theta^t) $$

EM 算法保证观测数据的对数似然单调不减。若其存在有限上界，则由单调有界定理可知，**对数似然值必定收敛，但无法保证达到全局最优。**