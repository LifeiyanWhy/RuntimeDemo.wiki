# iOS Runtime
&emsp;&emsp;OC 与C++、Java等语言类似都是面向对象语言，但是它们在很多方面是有所差别。其中区别很明显的一点就是OC是使用了“消息结构”，而非“函数调用”。两者的区别就像下面这样：

```
//消息结构
Object *obj = [Object new];
[obj performWith:parameter1 and:parameter2];
 
//函数调用
Object *obj = new Object;
obj->perform(parameter1,parameter2);
```
&emsp;&emsp;对于消息结构语言来说它运行期所执行的代码是由运行环境所决定的,换句话说在编译期对象并不知道要去执行哪个方法，而是在运行期使用动态绑定机制(通过消息传递机制和消息转发机制实现动态绑定)来查找并决定该调用哪个方法，而函数调用语言所调用的函数则是由编译器决定的。这种特性使得OC成为了一门动态语言。（举个例子，我们给button添加一个点击事件，如果没有实现这个方法编译期并不会报错，但是会在运行时（点击button的时候）导致程序崩溃）。
## 消息传递
&emsp;&emsp;消息传递是runtime的核心，那么到底什么是消息，我们来举一个给对象发送消息的例子。如下：

```
[objectA messageName:parameter];
```
&emsp;&emsp;上面例子就是给 objectA 发送了一条“消息”，其中 objectA 为“接受者”，messageName: 是“选择子”，parameter是“参数”，选择子和参数合起来叫做消息。那么这样的消息到底是如何传递执行的呢？首先，编译器会将这条消息转为一条C语言函数—— objc_msgSend()。

```
id objc_msgSend(id self, SEL op, ...)

//上面那个例子会转换为：
objc_msgSend(objectA,@selector(messageName:),parameter;
```
&emsp;&emsp;这个函数的第一个参数是消息的接受者，第二个是选择子，后面的则是消息的参数，参数可以是多个。转换后，objc_msgSend() 函数会根据自身的参数（也就是消息的接受者、选择子）去动态的查找合适的方法去执行。查找的过程就是先从接受者所属类的方法列表中去查找，如果找到就转去执行，如果没有找到就从该类的父类去查找，就这样沿着继承体系一直向上查找，直到找到合适的方法去执行，或者一直找到继承根部（NSObject）还没有找到,这个时候并不会直接报错，而是转去执行“消息转发机制”。
## 消息缓存

## 消息转发
 &emsp;&emsp;上面我们已经知道了什么时候会执行消息转发机制。下面就来了解一下消息转发机制。整个过程会经过会依次进行三个阶段（如果前面的步骤使得消息得以处理则不会再进行下面的步骤）。
 
-  动态方法解析
-  备援的接收者
-  完整的消息转发机制
### 动态方法解析

&emsp;&emsp;对象在接收到无法在消息传递阶段处理的消息时，首先会调用以下两个方法的其中一个,具体调用哪个取决于该方法是实例方法还是类方法：
```
+(BOOL)resolveClassMethod:(SEL)sel;  
+(BOOL)resolveInstanceMethod:(SEL)sel;
```
&emsp;&emsp;很显然，如果是实例方法调用 <font color=red>resolveInstanceMethod:</font>  ，如果是类方法调用 <font color=#FF0000>resolveClassMethod:</font> 。
&emsp;&emsp;以 resolveInstanceMethod: 方法为例，从方法名就可以看出，这个方法用来处理实例方法，它会在运行期看看是否能动态添加一个方法来处理当前的这个选择子，它的参数 sel 就是当前那个等待处理的选择子，返回值表示能否添加方法以处理当前选择子。  
&emsp;&emsp;另外，这里动态添加方法必须是编程者通过重写接收者所属类的 resolveInstanceMethod: 方法，并在该方法中调用函数 class_addMethod（后面会介绍） 将**已经实现的方法**添加给当前类，这样的话，当系统因无法处理该消息而调用到 重写后的resolveInstanceMethod: 方法时自然会执行到我们所写 class_addMethod 函数，从而动态的添加函数中所指定的方法到接受者所属类。换句话说，我们需要重写 resolveInstanceMethod: 方法，在这个方法中为消息接受者所属类添加方法，运行时只需要动态将指定方法添加给类，而不是系统自行添加，系统只负责调用执行 resolveInstanceMethod:。  
&emsp;&emsp;接下来我们来介绍一下 class_addMethod 这个函数：

```
class_addMethod(Class _Nullable cls, SEL _Nonnull name, IMP _Nonnull imp, 
                const char * _Nullable types)
```
&emsp;&emsp;下面是官方文档给出的解释：
```
/** 
 * Adds a new method to a class with a given name and implementation.
 * 
 * @param cls The class to which to add a method.
 * @param name A selector that specifies the name of the method being added.
 * @param imp A function which is the implementation of the new method. The function must take at least two arguments—self and _cmd.
 * @param types An array of characters that describe the types of the arguments to the method. 
 * 
 * @return YES if the method was added successfully, otherwise NO 
 *  (for example, the class already contains a method implementation with that name).
 *
 * @note class_addMethod will add an override of a superclass's implementation, 
 *  but will not replace an existing implementation in this class. 
 *  To change an existing implementation, use method_setImplementation.
 */
```
&emsp;&emsp;这个函数的作用就是根据给出的方法名和实现给一个类添加方法。四个参数分别是要添加方法的那个类(cls)、要添加的方法名(name)、该方法的实现部分(imp)、一个方法返回值以及参数类型的字符数组(types)。  
&emsp;&emsp;下面我们来看个例子:
创建一个名为 RTMTest 的类
```
//在 .h 文件中声明一个方法，.m 不去实现这个方法
.h
@interface RTMTest : NSObject
-(void)printString:(NSString *)string;
@end

.m
@implementation RTMTest
@end
```
&emsp;&emsp;接下来在 viewcontroller 调用这个方法
```
RTMTest *test = [[RTMTest alloc] init];
[test printString:@"runTime"];
```
&emsp;&emsp;这时候我们可以看到运行结果如下：
> [RTMTest printString:]: unrecognized selector sent to instance 0x6000006ddbe0'

&emsp;&emsp;很显然是抛出异常，原因是该方法（选择子）无法处理。下面我们来重写一下 resolveInstanceMethod 方法，在 RTMTest 类的 .m 文件中

```
#import "RTMTest.h"
//需要引入 objc/runtime.h 头文件
#import <objc/runtime.h>
@implementation RTMTest
+(BOOL)resolveInstanceMethod:(SEL)sel{
    if (sel == @selector(printString:)) {
        class_addMethod([self class], @selector(printString:), class_getMethodImplementation(self, @selector(addMethodPrintString:)), "v@:@");
        return YES;
    }
    return [super resolveInstanceMethod:sel];
}
// "v@:@" 表示返回值类型为 void ,有一个参数
-(void)addMethodPrintString:(NSString *)string{
    NSLog(@"%@",string);
}
@end
```
执行结果
> 2018-10-23 19:54:17.072048+0800 RuntimeTest[1301:878223] runTime
### 备援接收者

如果执行了 resolveInstanceMethod: 方法后消息还未得到处理，便会调用 <font color=red>forwardingTargetForSelector:</font> 方法,从方法名就可以出这个方法的作用就是为选择子添加代理，也就是说看看能不能把消息转发给其他接收者（成为备援接收者）来处理。

```
-(id)forwardingTargetForSelector:(SEL)aSelector;
```
方法的返回值是备援接收者（若没有找到备援接受者返回nil），参数是等待处理的选择子。同样以上面那个类为例看看这个方法,同样在 RTMTest 类中声明不实现这个方法，并在 viewcontroller 中调用： 

```
RTMTest.m

@implementation RTMTest

+(BOOL)resolveInstanceMethod:(SEL)sel{
    return YES;
}

-(id)forwardingTargetForSelector:(SEL)aSelector{
    if (aSelector == @selector(printString:)) {
        //将该消息转给 ViewController 的实例对象去处理
        return [[ViewController alloc] init];
    }
    return  [super forwardingTargetForSelector:aSelector];
}
@end

ViewController.h
//在 ViewController 中实现这个方法
-(void)printString:(NSString *)string{
    NSLog(@"%@",string);
}
```
可以看到运行结果，显然成功地将等待处理的消息转给 ViewController 执行了
> 2018-10-23 20:32:49.201074+0800 RuntimeTest[1641:1298070] runTime
### 完整的消息转发机制

&emsp;&emsp;如果执行完上一步消息还没有得到处理，就会启用**完整的消息转发机制**：  
&emsp;&emsp;首先调用 methodSignatureForSelector:  方法获取待处理方法的方法签名（包含方法的返回值类型、参数），如果获取不到返nil并调用 doesNotRecognizeSelector: 从而程序崩溃，获取到则返回该方法签名，继续往下进行，创建一个 NSInvocation 对象，将待处理消息的相关细节封装到这个对象中，然后调用
 -(void)forwardInvocation:(NSInvocation *)anInvocation 方法。    

```
@implementation RTMTest
+ (BOOL)resolveInstanceMethod:(SEL)sel {
    return YES;
}

- (id)forwardingTargetForSelector:(SEL)aSelector {
    return nil;
}

- (NSMethodSignature *)methodSignatureForSelector:(SEL)aSelector {
    if (aSelector == @selector(printString:)) {
        return [NSMethodSignature signatureWithObjCTypes:"v@:@"];
    }
    
    return [super methodSignatureForSelector:aSelector];
}

- (void)forwardInvocation:(NSInvocation *)anInvocation {
    if ([anInvocation selector] == @selector(printString:)) {
        ViewController *viewController = [[ViewController alloc] init];
        //将待处理消息发送给对象 viewController
        [anInvocation invokeWithTarget:viewController];
    }
}
@end
```
执行结果如下：
> 2018-10-23 21:37:49.109146+0800 RuntimeTest[2146:2009193] runTime

显然，成功地将待处理消息转发给了viewController并得以处理（前提是ViewController中实现了这个方法）。
### doesNotRecognizeSelector:
&emsp;&emsp;如果进行了以上步骤消息还没有得到处理就会调用 doesNotRecognizeSelector: 方法抛出异常。举个例子，如果我们给一个button添加点击事件而没有实现该方法，这个时候再去点击这个button我们会发现程序会崩溃并打印如下错误信息：
> -[ViewController touchButton]: unrecognized selector sent to instance 0x7fe3d1c0b200

此异常表示选择子最终未能得到处理。