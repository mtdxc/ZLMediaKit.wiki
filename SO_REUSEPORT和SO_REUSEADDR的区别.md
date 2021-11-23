详谈套接字中SO_REUSEPORT和SO_REUSEADDR的区别

# Socket的基本背景
在讨论这两个选项的区别时，我们需要知道的是BSD实现是所有socket实现的起源。基本上其他所有的系统某种程度上都参考了BSD socket实现（或者⾄少是其接⼝），然后开始了它们⾃⼰的独⽴发展进化。显然，BSD本⾝也是随着时间在不断发展变化的。所以较晚参考BSD的系统⽐较早参考BSD的系统多⼀些特性。所以理解BSD socket实现是理解其他socket实现的基⽯。下⾯我们就分析⼀下BSD socket实现。
在这之前，我们⾸先要明⽩如何唯⼀识别TCP/UDP连接。TCP/UDP是由以下五元组唯⼀地识别的:
```
{<protocol>, <src addr>, <src port>, <dest addr>, <dest port>}
```
这些数值组成的任何独特的组合可以唯⼀地确⼀个连接。那么，对于任意连接，这五个值都不能完全相同。否则的话操作系统就⽆法区别这些连接了。

⼀个socket的协议是在⽤socket()初始化的时候就设置好的。源地址（source address）和源端⼝（source port）在调⽤bind()的时候设置。⽬的地址（destination address）和⽬的端⼝（destination port）在调⽤connect()的时候设置。其中UDP是⽆连接的，UDP socket可以在未与⽬的端⼝连接的情况下使⽤。但UDP也可以在某些情况下先与⽬的地址和端⼝建⽴连接后使⽤。在使⽤⽆连接UDP发送数据的情况下，如果没有显式地调⽤bind()，操作系统会在第⼀次发送数据时⾃动将UDP socket与本机的地址和某个端⼝绑定（否则的话程序⽆法接受任何远程主机回复的数据）。同样的，⼀个没有绑定地址的TCPsocket也会在建⽴连接时被⾃动绑定⼀个本机地址和端⼝。
如果我们⼿动绑定⼀个端⼝，我们可以将socket绑定⾄端⼝0，绑定⾄端⼝0的意思是让操作系统决定使⽤哪个端⼝（⼀般是从⼀组操作系统特定的提前决定的端⼝数范围中），也就是任何端⼝的意思。同样的，我们也可使⽤⼀个通配符来让系统决定绑定哪个源地址（ipv4通配符为0.0.0.0，ipv6通配符为::）。⽽与端⼝不同的是，⼀个socket可以被绑定到主机上所有接⼝所对应的地址中的任意⼀个。基于连接在本socket的⽬的地址和路由表中对应的信息，操作系统将会选择合适的地址来绑定这个socket，并⽤这个地址来取代之前的通配符IP地址。
在默认情况下，任意两个socket不能被绑定在同⼀个源地址和源端⼝组合上。⽐如说我们将socketA绑定在A:X地址，将socketB绑定在B:Y地址，其中A和B是IP地址，X和Y是端⼝。那么在A==B的情况下X!=Y必须满⾜，在X==Y的情况下A!=B必须满⾜。
需要注意的是，如果某⼀个socket被绑定在通配符IP地址下，那么事实上本机所有IP都会被系统认为与其绑定了。例如⼀个socket绑定了0.0.0.0:21，在这种情况下，任何其他socket不论选择哪⼀个具体的IP地址，其都不能再绑定在21端⼝下。因为通配符IP0.0.0.0与所有本地IP都冲突。
以上所有内容基本上在主要操作系统中都相同。⽽各个中SO_REUSEADDR会有不同的含义。⾸先我们来讨论BSD实现。因为BSD试试其他所有socket实现⽅法的源头。

# BSD
## SO_REUSEADDR
如果在⼀个socket绑定到某⼀地址和端⼝之前设置了其SO_REUSEADDR的属性，那么除⾮本socket与产⽣了尝试与另⼀个socket绑定到 **完全相同** 的源地址和源端⼝组合的冲突，否则这个socket就可成功绑定这个地址端⼝对。这听起来似乎和之前⼀样。但是其中的关键字是**完全**。SO_REUSEADDR主要改变了系统对待通配符IP地址冲突的⽅式。
不⽤SO_REUSEADDR的话，如果我们将socketA绑定到0.0.0.0:21，那么任何将本机其他socket绑定到端⼝21的举动（如绑定到192.168.1.1:21）都会导致EADDRINUSE错误。因为0.0.0.0是⼀个通配符IP地址，意味着任意⼀个IP地址，所以任何其他本机上的IP地址都被系统认为已被占⽤。
如果设置了SO_REUSEADDR选项，因为0.0.0.0:21和192.168.1.1:21并不是完全相同的地址端⼝对（其中⼀个是通配符IP地址，另⼀个是⼀个本机的具体IP地址），这样的绑定是可以成功的。
需要注意的是，⽆论socketA和socketB初始化的顺序如何，只要设置了SO_REUSEADDR，绑定都会成功；⽽只要没有设置SO_REUSEADDR，绑定都不会成功。
下⾯的表格列出了⼀些可能的情况及其结果。
| SO_REUSEADDR | socketA | socketB | Result |
|--------------|---------|---------|--------|
| ON / OFF | 192.168.1.1:21 | 192.168.1.1:21 | ERROR（EADDRINUSE）|
| ON / OFF | 192.168.1.1:21 | 10.0.1.1:21 | OK |
| ON / OFF | 10.0.1.1:21 | 192.168.1.1:21 | OK |
| OFF | 192.168.1.1:21 | 0.0.0.0:21 | ERROR（EADDRINUSE）|
| OFF | 0.0.0.0:21 | 192.168.1.1:21 | ERROR（EADDRINUSE）| 
| ON | 192.168.1.1:21 | 0.0.0.0:21 | OK |
| ON | 0.0.0.0:21 | 192.168.1.1:21 | OK |

这个表格假定socketA已经成功地绑定了表格中对应的地址，然后socketB被初始化了，其SO_REUSEADDR设置的情况如表格第⼀列所⽰，然后socketB试图绑定表格中对应地址。Result列是其绑定的结果。如果第⼀列中的值是ON/OFF，那么不管SO_REUSEADDR设置与否，都与结果⽆关

上⾯讨论了SO_REUSEADDR对通配符IP地址的作⽤，但其并不只有这⼀作⽤。其另⼀作⽤也是为什么⼤家在进⾏服务器端编程的时候会采⽤SO_REUSEADDR选项的原因。为了理解其另⼀个作⽤及其重要应⽤，我们需要先更深⼊地讨论⼀下TCP协议的⼯作原理。

每⼀个socket都有其相应的发送缓冲区（buffer）。当成功调⽤其send()⽅法的时候，实际上我们所要求发送的数据并不⼀定被⽴即发送出去，⽽是被添加到了发送缓冲区中。对于UDP socket来说，即使不是马上被发送，这些数据⼀般也会被很快发送出去。但对于TCP socket来说，在将数据添加到发送缓冲区之后，可能需要等待相对较长的时间之后数据才会被真正发送出去。因此，当我们关闭了⼀个TCP socket之后，其发送缓冲区中可能实际上还仍然有等待发送的数据。但此时因为send()返回了成功，我们的代码认为数据已经实际上被成功发送了。如果TCP socket在我们调⽤close()之后直接关闭，那么所有这些数据都将会丢失，⽽我们的代码根本不会知道。但是，TCP是⼀个可靠的传输层协议，直接丢弃这些待传输的数据显然是不可取的。实际上，如果在socket的发送缓冲区中还有待发送数据的情况下调⽤了其close()⽅法，其将会进⼊⼀个所谓的TIME_WAIT状态。在这个状态下，socket将会持续尝试发送缓冲区的数据直到所有数据都被成功发送或者直到超时，超时被触发的情况下socket将会被强制关闭。

操作系统的kernel在强制关闭⼀个socket之前的最长等待时间被称为延迟时间（Linger Time）。在⼤部分系统中延迟时间都已经被全局设置好了，并且相对较长（⼤部分系统将其设置为2分钟）。我们也可以在初始化⼀个socket的时候使⽤SO_LINGER选项来特定地设置每⼀个socket的延迟时间。我们甚⾄可以完全关闭延迟等待。但是需要注意的是，将延迟时间设置为0（完全关闭延迟等待）并不是⼀个好的编程实践。因为优雅地关闭TCP socket是⼀个⽐较复杂的过程，过程中包括与远程主机交换数个数据包（包括在丢包的情况下的丢失重传），⽽这个数据包交换的过程所需要的时间也包括在延迟时间中。
如果我们停⽤延迟等待，socket不⽌会在关闭的时候直接丢弃所有待发送的数据，⽽且总是会被强制关闭（由于TCP是⾯向连接的协议，不与远端端⼝交换关闭数据包将会导致远端端⼝处于长时间的等待状态）。通常我们并不推荐在实际编程中这样做。TCP断开连接的过程超出了本⽂讨论的范围，如果对此有兴趣，可以参考这个页⾯。并且实际上，如果我们禁⽤了延迟等待，⽽我们的程序没有显式地关闭socket就退出了，BSD（可能包括其他系统）会忽略我们的设置进⾏延迟等待。例如，如果我们的程序调⽤了exit()⽅法，或者其进程被使⽤某个信号终⽌了（包括进程因为⾮法内存访问之类的情况⽽崩溃）。所以我们⽆法百分之百保证⼀个socket在所有情况下忽略延迟等待时间⽽终⽌。

这⾥的问题在于操作系统如何对待处于TIME_WAIT阶段的socket。如果SO_REUSEADDR选项没有被设置，处于TIME_WAIT阶段的socket任然被认为是绑定在原来那个地址和端⼝上的。直到该socket被完全关闭之前（结束TIME_WAIT阶段），任何其他企图将⼀个新socket绑定该该地址端⼝对的操作都⽆法成功。这⼀等待的过程可能和延迟等待的时间⼀样长。
所以我们并不能马上将⼀个新的socket绑定到⼀个刚刚被关闭的socket对应的地址端⼝对上。在⼤多数情况下这种操作都会失败。

然⽽，如果我们在新的socket上设置了SO_REUSEADDR选项，如果此时有另⼀个socket绑定在当前的地址端⼝对且处于TIME_WAIT阶段，那么这个已存在的绑定关系将会被忽略。事实上处于TIME_WAIT阶段的socket已经是半关闭的状态，将⼀个新的socket绑定在这个地址端⼝对上不会有任何问题。这样的话原来绑定在这个端⼝上的socket⼀般不会对新的socket产⽣影响。但需要注意的是，在某些时候，将⼀个新的socket绑定在⼀个处于TIME_WAIT阶段但仍在⼯作的socket所对应的地址端⼝对会产⽣⼀些我们并不想要的，⽆法预料的负⾯影响。但这个问题超过了本⽂的讨论范围。⽽且幸运的是这些负⾯影响在实践中很少见到。

最后，关于SO_REUSEADDR，我们还要注意的⼀件事是，以上所有内容 **只要对新的socket设置了SO_REUSEADDR就成⽴**。⾄于原有的已经绑定在当前地址端⼝对上的，处于或不处于TIME_WAIT阶段的socket是否设置了SO_REUSEADDR并⽆影响。决定bind操作是否成功的代码，仅仅会检查新的被传递到bind()⽅法的socket的SO_REUSEADDR选项。其他涉及到的socket的SO_REUSEADDR选项并不会被检查。

## SO_REUSEPORT

许多⼈将SO_REUSEADDR当成了SO_REUSEPORT。基本上来说，SO_REUSEPORT允许我们将任意数⽬的socket绑定到完全相同的源地址端⼝对上，只要**所有之前绑定的socket都设置了SO_REUSEPORT选项** 。如果第⼀个绑定在该地址端⼝对上的socket没有设置SO_REUSEPORT，⽆论之后的socket是否设置SO_REUSEPORT，其都⽆法绑定在与这个地址端⼝完全相同的地址上。除⾮第⼀个绑定在这个地址端⼝对上的socket释放了这个绑定关系。与SO_REUSEADDR不同的是，处理SO_REUSEPORT的代码不仅会检查当前尝试绑定的socket的SO_REUSEPORT，⽽且也会检查之前已绑定了当前尝试绑定的地址端⼝对的socket的SO_REUSEPORT选项。

SO_REUSEPORT并不等于SO_REUSEADDR。这么说的含义是如果⼀个已经绑定了地址的socket没有设置SO_REUSEPORT，⽽另⼀个新socket设置了SO_REUSEPORT且尝试绑定到与当前socket完全相同的端⼝地址对，这次绑定尝试将会失败。同时，如果当前socket已经处于TIME_WAIT阶段，⽽这个设置了SO_REUSEPORT选项的新socket尝试绑定到当前地址，这个绑定操作也会失败。为了能够将新的socket绑定到⼀个当前处于TIME_WAIT阶段的socket对应的地址端⼝对上，我们要么需要在绑定之前设置这个新socket的SO_REUSEADDR选项，要么需要在绑定之前给两个socket都设置SO_REUSEPORT选项。当然，同时给socket设置SO_REUSEADDR和SO_REUSEPORT选项是也是可以的。

SO_REUSEPORT是在SO_REUSEADDR之后被添加到BSD系统中的。这也是为什么现在有些系统的socket实现⾥没有SO_REUSEPORT选项。因为它们在这个选项被加⼊BSD系统之前参考了BSD的socket实现。⽽在这个选项被加⼊之前，BSD系统下没有任何办法能够将两个socket绑定在完全相同的地址端⼝对上。

Connect()返回EADDRINUSE？

有些时候bind()操作会返回EADDRINUSE错误。但奇怪的是，在我们调⽤connect()操作时，也有可能得到EADDRINUSE错误。这是为什么呢？为何⼀个我们尝试令当前端⼝建⽴连接的远程地址也会被占⽤呢？难道将多个socket连接到同⼀个远程地址的操作会有什么问题产⽣吗？
正如本⽂之前所说，⼀个连接关系是由⼀个五元组确定的。对于任意的连接关系⽽⾔，这个五元组必须是唯⼀的。否则的话，系统将⽆法分辨两个连接。⽽现在当我们采⽤了地址复⽤之后，我们可以将两个采⽤相同协议的socket绑定到同⼀地址端⼝对上。这意味着对这两个socket⽽⾔，五元组⾥的```{<protocol>, <src addr>, <src port>}```已经相同了。在这种情况下，如果我们尝试将它们都连接到同⼀个远程地址端⼝上，这两个连接关系的五元组将完全相同。也就是说，产⽣了两个完全相同的连接。在TCP协议中这是不被允许的（UDP是⽆连接的）。如果这两个完全相同的连接种的某⼀个接收到了数据，系统将⽆法分辨这个数据到底属于哪个连接。所以在这种情况下，⾄少这两个socket所尝试连接的远程主机的地址和端⼝不能相同。只有如此，系统才能继续区分这两个连接关系。
所以当我们将两个采⽤相同协议的socket绑定到同⼀个本地地址端⼝对上后，如果我们还尝试让它们和同⼀个⽬的地址端⼝对建⽴连接，第⼆个尝试调⽤connect()⽅法的socket将会报EADDRINUSE的错误，这说明⼀个拥有完全相同的五元组的socket已经存在了。

## Multicast Address
相对于⽤于⼀对⼀通信的unicast地址，multicast地址⽤于⼀对多通信。IPv4和IPv6都拥有multicast地址。但是IPv4中的
multicast实际上在公共⽹路上很少被使⽤。
SO_REUSEADDR的意义在multicast地址的情况下会与之前有所不同。在这种情况下，SO_REUSEADDR允许我们将多个socket绑定⾄完全相同的源⼴播地址端⼝对上。换句话说，对于multicast地址⽽⾔，SO_REUSEADDR的作⽤相当于unicast通信中的SO_REUSEPORT。事实上，在multicast情况下，SO_REUSEADDR和SO_REUSEPORT的作⽤完全相同。

# FreeBSD/OpenBSD/NetBSD
所有这些系统都是参考了较新的原⽣BSD系统代码。所以这三个系统提供与BSD完全相同的socket选项，这些选项的含义与原⽣BSD完全相同。
# MacOS X
MacOS X的核⼼代码实现是基于较新版本的原⽣BSD的BSD风格的UNIX，所以MacOS X提供与BSD完全相同的socket选项，并且它们的含义也与BSD系统相同。

# iOS
iOS事实上是⼀个略微改造过的MacOS X，所以适⽤于MacOS X的也适⽤于iOS。

# Linux
在Linux3.9之前，只有SO_REUSEADDR选项存在。这个选项的作⽤基本上同BSD系统下相同。但其仍有两个重要的区别。
第⼀个区别是如果⼀个处于监听（服务器）状态下的TCP socket已经被绑定到了⼀个通配符IP地址和⼀个特定端⼝下，那么不论这两个socket有没有设置SO_REUSEADDR选项，任何其他TCP socket都⽆法再被绑定到相同的端⼝下。即使另⼀个socket使⽤了⼀个具体IP地址（像在BSD系统中允许的那样）也不⾏。⽽⾮监听（客户）TCP socket则⽆此限制。
第⼆个区别是对于UDP socket来说，SO_REUSEADDR的作⽤和BSD中SO_REUSEPORT完全相同。所以两个UDP socket如果都设置了SO_REUSEADDR的话，它们就可以被绑定在⼀组完全相同的地址端⼝对上。
Linux3.9加⼊了SO_REUSEPORT选项。只要所有socket（包括第⼀个）在绑定地址前设置了这个选项，两个或多个，TCP或UDP，监听（服务器）或⾮监听（客户）socket就可以被绑定在完全相同的地址端⼝组合下。同时，为了防⽌端⼝劫持（port hijacking），还有⼀个特别的限制：**所有试图绑定在相同的地址端⼝组合的socket必须属于拥有相同⽤户ID的进程**。所以⼀个⽤户⽆法从另⼀个⽤户那⾥“偷窃”端⼝。
除此之外，对于设置了SO_REUSEPORT选项的socket，Linux kernel还会执⾏⼀些别的系统所没有的特别的操作：对于绑定于同⼀地址端⼝组合上的UDP socket，kernel尝试在它们之间平均分配收到的数据包；对于绑定于同⼀地址端⼝组合上的TCP监听socket，kernel尝试在它们之间平均分配收到的连接请求（调⽤accept()⽅法所得到的请求）。这意味着相⽐于其他允许地址复⽤但随机将收到的数据包或者连接请求分配给连接在同⼀地址端⼝组合上的socket的系统⽽⾔，Linux尝试了进⾏流量分配上的优化。⽐如⼀个简单的服务器进程的⼏个不同实例可以⽅便地使⽤SO_REUSEPORT来实现⼀个简单的负载均衡，⽽且这个**负载均衡有kernel负责，对程序来说完全免费**！

# Android
Android的核⼼部分是略微修改过的Linux kernel，所以所有适⽤于Linux的操作也适⽤于Android。

# Windows
Windows仅有SO_REUSEADDR选项。在Windows中对⼀个socket设置SO_REUSEADDR的效果与在BSD下同时对⼀个socket设置SO_REUSEPORT和SO_REUSEADDR相同。但其区别在于：即使另⼀个已绑定地址的socket并没有设置SO_REUSEADDR，⼀个设置了SO_REUSEADDR的socket总是可以绑定到与另⼀个已绑定的socket完全相同的地址端⼝组合上。这个⾏为可以说是有些危险的。因为它允许了⼀个应⽤从另⼀个引⽤已连接的端⼝上偷取数据。微软意识到了这个问题，因此添加了另⼀个socket选项：SO_EXCLUSIVEADDRUSE。对⼀个socket设置SO_EXCLUSIVEADDRUSE可以确保⼀旦该socket绑定了⼀个地址端⼝组合，任何其他socket，不论设置SO_REUSEADDR与否，都⽆法再绑定当前的地址端⼝组合。

# Solaris
Solaris是SunOS的继任者。SunOS从某种程度上来说也是⼀个较早版本的BSD的⼀个⽀路。因此Solaris只提供SO_REUSEADDR，且其表现和BSD系统中基本相同。据我所知，在Solaris系统中⽆法实现与SO_REUSEPORT相同的功能。这意味着在Solaris中⽆法将两个socket绑定到完全相同的地址端⼝组合下。
与Windows类似的是，Solaris也为socket提供独占绑定的选项——SO_EXCLBIND。如果⼀个socket在绑定地址前设置了这个选项，即使其他socket设置了SO_REUSEADDR也将⽆法绑定⾄相同地址。例如：如果socketA绑定在了通配符IP地址下，⽽socketB设置了SO_REUSEADDR且绑定在⼀个具体IP地址和与socketA相同的端⼝的组合下，这个操作在socketA没有设置SO_EXCLBIND的情况下会成功，否则会失败。
# Reference: 
以上这篇详谈套接字中SO_REUSEPORT和SO_REUSEADDR的区别就是⼩编分享给⼤家的全部内容了，希望能给⼤家⼀个参考，也希望⼤家多多⽀持。