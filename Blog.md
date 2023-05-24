# Compose와 함께 Motion Layout을 사용하여 애니메이션 구현하기

오늘은 MotionLayout을 사용하여 애니메이션을 구현해보려구 합니다.

Jetpack compose를 사용하면서 하나의 animation을 구현하려고 할 때, 변경하는 요소마다 animate value를 적용해야하는게 너무 힘들었던 경험이 있습니다. ( 쌓여가는 animateState들...)

애니메이션을 한번에 처리하기 좋은 MotionLayout을 사용하여 애니메이션을 처리하는 방법을 알아보려구 합니다.

## 자꾸자꾸 MotionLayout이라고 하는데 무엇이냐

> MotionLayout은 ConstraintLayout의 서브 클래스이며 ConstraintLayout의 다양한 레이아웃 기능을 기초로 가지고 있다. MotionLayout은 레이아웃 전환과 복잡한 모션 처리 사이를 연결한다.
라고 Android Developer에 적혀있습니다;
> 

한마디로 ConstraintLayout이고 애니메이션을 위해 만들어졌구나~라고 이해하면 됩니다.

### 근데 Compose에서는 ConstraintLayout의 이점이 없지 않나?

Compose는 깊은 레이아웃 계층 구조는 효율적으로 처리하기 때문에, ConstraintLayout이 계층 구조를 평평하게 만드는 이점이 Compose를 사용하면 굳이 사용하지 않아도 되다고 하더군요.
공식 문서에 따르면 Constraintlayout은 다음 시나리오에서 사용을 고려하라고 합니다.

- 코드의 가독성을 향상시키기 위해(여러 Row와 Column을 중첩하지 않도록 한다)
- 다른 컴포저블을 기준으로 컴포저블을 배치하거나, 가이드라인 , 배리어 등등을 사용하는 경우

하지만 SubClass의 Motion Layout을 사용하면 애니메이션을 쉽게 구현할 수 있다는 점도 ConstraintLayout을 사용하는 하나의 시나리오가 되지 않을까 싶습니다.

## MotionLayout사용하기

MotionLayout을 사용하기 위해서는 ConstraintLayout 종속성을 추가해줘야합니다. 저는 Compose에서 사용할것이기 때문에  다음과 같이 추가했습니다.

```
implementation "androidx.constraintlayout:constraintlayout-compose:1.0.1" // stable
implementation "androidx.constraintlayout:constraintlayout-compose:1.1.0-alpha09" // onSwipe가능

```

1.1.0부터 json에서 onSwipe를 JSON에서 지정할 수 있어서 저는1.1.0버전을 사용해보도록하겠습니다.

## MotionLayout으로 어떤 것을 만들어볼까?
![snack_details](https://github.com/014967/ReadmeImages/assets/62296097/a981266e-95c3-4d09-ae2c-37e13b62b95f)


위의 동작을 MotionLayout으로 만들어보겠습니다.

## 컴포저블로 필요한 요소는 다음으로 지정했습니다.
![KakaoTalk_Photo_2023-05-24-20-04-08](https://github.com/014967/ReadmeImages/assets/62296097/bdd90c16-d008-4648-b5d5-1113214c39c1)

## 각각 후다닥 만들어보자.

각각 컴포저블들을 만들고서, 이제 MotionLayout을 사용하려고합니다.

```
@OptIn(ExperimentalMotionApi::class)
@Composable
fun SnackDetail(
    modifier: Modifier = Modifier,
) {
    MotionLayout(
        motionScene = , progress = ) { // MotionLayoutScope

    }
}

```

매개변수로 motionScene와 progress를 받는군요.
각각 무엇을 의미하는 걸까요?

### motionScene

```
@Immutable
interface MotionScene {
    fun setConstraintSetContent(name: String, content: String)
    fun setTransitionContent(name: String, content: String)
    fun getConstraintSet(name: String): String?
    fun getConstraintSet(index: Int): String?
    fun getTransition(name: String): String?
    fun setUpdateFlag(needsUpdate: MutableState<Long>)
    fun setDebugName(name: String?)
    fun getForcedProgress(): Float
    fun resetForcedProgress()
    fun getForcedDrawDebug(): MotionLayoutDebugFlags
}

@SuppressLint("ComposableNaming")
@Composable
fun MotionScene(@Language("json5") content: String): MotionScene {
    return remember(content) {
        JSONMotionScene(content)
    }
}

internal class JSONMotionScene(@Language("json5") content: String) : EditableJSONLayout(content),
    MotionScene {
/.../
}

```

MotionScene는 여러개의 ConstraintSets 사이에서 애니메이션을 적용하기위한 MotionLayout들의 정보입니다.
이 MotionScene는 JsonMotionScene가 구현하고 있고, 우리는 Json파일을 String으로 변환하여 MotionScene를 생성할 수 있습니다.

### progress?

MotionLayout은 처음 상태와 애니메이션 이후의 상태를 ConstraintSet으로 정의해서 start -> end의 과정을 애니메이션으로 표현해줍니다.
이 progress는 end상태까지의 진행도라고 생각하시면 됩니다.
0일 경우 초기상태 , 1f 일 경우 end상태입니다.

## 위의 두 정보만 알아도 애니메이션을 구현할 수 있으니, 이제 MotionScene의 정보를 담은 Json을 생성해보겟습니다.

```
{
	"ConstraintSets": {
		"start":{
		},
		"end":{
		}
	}
}

```

기본적으로 ConstraintSets는 위와 같이 구성됩니다.
start에서는 초기의 Composable들의 위치를 잡아주면 됩니다.

처음 배경화면 부터 위치를 잡아보겠습니다.
constraint의 사용법처럼 top, start, bottom, end의 범위를 잡아주시면 되고, width나 height 도 지정할 수 있습니다.


![KakaoTalk_Photo_2023-05-24-20-24-36](https://github.com/014967/ReadmeImages/assets/62296097/5d3e32ce-b699-4bce-9cf4-c148786551d0)
![KakaoTalk_Photo_2023-05-24-20-30-53](https://github.com/014967/ReadmeImages/assets/62296097/4bf5d94c-f96f-428f-8109-53ce32f70188)

https://github.com/014967/ReadmeImages/assets/62296097/5c6276b8-bd6a-47d1-aab4-81d731708d21

![out1](https://github.com/014967/ReadmeImages/assets/62296097/71e5d650-bd00-4515-9016-3aa45068e9e8)

