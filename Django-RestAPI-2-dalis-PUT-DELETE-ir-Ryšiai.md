## Update, Delete

Jeigu norime pakoreguoti ar ištrinti pranešimą, pirmiausia susikurkime naują *views* klasę, kuri rodytų atskirus pranešimus pagal numerį, nurodytą URL:

```python
class PostDetail(generics.RetrieveUpdateDestroyAPIView):
    queryset = Post.objects.all()
    serializer_class = PostSerializer
    permission_classes = [permissions.IsAuthenticatedOrReadOnly]
```

Atkreipkime dėmesį, kad klasė paveldi *RetrieveUpdateDestroyAPIView*. Užregistruokime rodinį *urls.py*:

```python
urlpatterns = [
    path('posts', PostList.as_view()),
    path('posts/<int:pk>', PostDetail.as_view()),
]
```
![image](https://user-images.githubusercontent.com/22573801/201176174-cd1a617a-dae4-465a-ba1e-aa1e3a2921ef.png)

Problema - bet koks prisiregistravęs vartotojas gali trinti tiek savo, tiek svetimus pranešimus. Paveikslėlyje matome vartotoją 'juzeris', kuris ką tik sėkmingai pakoregavo vartotojo 'jt' pranešimą. 

*Norėdami turėti galimybę paprastai prisijungti per DRF vartotojo sąsają, į api_example/urls.py sąrašą įrašykime:*

```python
path('api-auth/', include('rest_framework.urls', namespace='rest_framework'))
```

Tam kad galėtumėm trinti ir koreguoti tik savo pranešimus, *PostDetail* klasę turime papildyti metodais:

```python
from rest_framework.exceptions import ValidationError

    def delete(self, request, *args, **kwargs):
        post = Post.objects.filter(pk=kwargs['pk'], user=self.request.user)
        if post.exists():
            return self.destroy(request, *args, **kwargs)
        else:
            raise ValidationError('Negalima trinti svetimų pranešimų!')
```

pranešimą išfiltravome pagal sąlygą, kad pranešėjas būtų prisiregistravęs asmuo, o pranešimas būtų tas, kurį bandome trinti. Jeigu šios aplinkybės sutampa, pranešimas trinamas. Kitu atveju iškeliame klaidą, kad negalima vykdyti tokios užklausos. 

![image](https://user-images.githubusercontent.com/22573801/201176252-1cc8346f-cd20-4db4-aa12-03855c4b15f1.png)

Analogiškai ir su PUT metodu:

```python
    def put(self, request, *args, **kwargs):
        post = Post.objects.filter(pk=kwargs['pk'], user=self.request.user)
        if post.exists():
            return self.update(request, *args, **kwargs)
        else:
            raise ValidationError('Negalima koreguoti svetimų pranešimų!')
```

## Ryšiai

Pridėkime prie API mūsų komentarų skiltį. Pradėkime nuo *serializers.py*:

```python
class CommentSerializer(serializers.ModelSerializer):
    user = serializers.ReadOnlyField(source='user.username')
    user_id = serializers.ReadOnlyField(source='user.id')

    class Meta:
        model = Comment
        fields = ['id', 'user', 'user_id', 'post', 'body', 'created']
```

sukurkime *view*:

```python
class CommentList(generics.ListCreateAPIView):
    queryset = Comment.objects.all()
    serializer_class = CommentSerializer
    permission_classes = [permissions.IsAuthenticatedOrReadOnly]
    
    def perform_create(self, serializer):
        serializer.save(user=self.request.user)
```

įdėkime *endpoint'ą* į *urls*:

```python
path('comments', CommentList.as_view()),
```

![image](https://user-images.githubusercontent.com/22573801/201176308-e088fd81-4aeb-42ee-9546-41095451d13c.png)

Turime galimybę komentuoti :)
Dabar matome, kad visi komentarai guli vienoje krūvoje. Galima pasidaryti taip, kad matytumėm komentarus pagal straipsnį. Klasę *CommentList* papildykime metodu:

```python
    def get_queryset(self):
        post = Post.objects.get(pk=self.kwargs['pk'])
        return Comment.objects.filter(post=post)
```
Kadangi *queryset* šiek tiek sudėtingesnis, apsibrėžėme jį per metodą. Logika - grąžiname tik tuos komentarus, kurių straipsnio id yra nurodyta URL.

pakoreguokime *urls.py*:

```python
path('posts/<int:pk>/comments', CommentList.as_view()),
```

Tačiau dabar nebeveiks /comments end-pointas :) Sutvarkyti galime arba filtruodami args'us ir ieškodami ar yra pk:
```
class CommentList(generics.ListCreateAPIView):
    queryset = Comment.objects.all()
    serializer_class = CommentSerializer
    permission_classes = [permissions.IsAuthenticatedOrReadOnly]
    
    def perform_create(self, serializer):
        serializer.save(user=self.request.user)

    def get_queryset(self):
        if 'pk' in self.kwargs:
            print('hey')
            post = Post.objects.get(pk=self.kwargs['pk'])
            return Comment.objects.filter(post=post)
        else:
            return Comment.objects.all()
```

Arba tiesiog sukurti dvi view klases. Pastarąjį variantą ir išmėginkime:

```
class CommentList(generics.ListAPIView):
    queryset = Comment.objects.all()
    serializer_class = CommentSerializer
    permission_classes = [permissions.IsAuthenticatedOrReadOnly]

    def perform_create(self, serializer):
        serializer.save(user=self.request.user)


class PostsCommentList(generics.ListCreateAPIView):
    queryset = Comment.objects.all()
    serializer_class = CommentSerializer
    permission_classes = [permissions.IsAuthenticatedOrReadOnly]

    def get_queryset(self):
        post = Post.objects.get(pk=self.kwargs['pk'])
        return Comment.objects.filter(post=post)

    def perform_create(self, serializer):
        post = Post.objects.get(pk=self.kwargs['pk'])
        serializer.save(user=self.request.user, post=post)
```

CommentList view klasę palikome tik komentarų skaitymui. Nepamirškite paredaguoti urls.py:
```
    path('comments', CommentList.as_view()),
    path('posts/<int:pk>/comments', PostsCommentList.as_view())
```

Išlieka dar viena problema - iš konkretaus straipsnio komentarų puslapio galima komentuoti visus straipsnius. Pakoreguokime *perform_create* metodą:

```python
    def perform_create(self, serializer):
        post = Post.objects.get(pk=self.kwargs['pk'])
        serializer.save(user=self.request.user, post=post)
```

*Serializeryje* nurodykime, kad post laukas yra *read-only*:

```python
class CommentSerializer(serializers.ModelSerializer):
    user = serializers.ReadOnlyField(source='user.username')
    user_id = serializers.ReadOnlyField(source='user.id')
    post = serializers.ReadOnlyField(source='post.id')

    class Meta:
        model = Comment
        fields = ['id', 'user', 'user_id', 'post', 'body', 'created']
```

![image](https://user-images.githubusercontent.com/22573801/201176373-a958d7f0-4086-4975-9eca-45969e5a92a6.png)

Padarykime PUT ir DELETE galimybę komentarams:

*views.py*:

```python
class CommentDetail(generics.RetrieveUpdateDestroyAPIView):
    queryset = Comment.objects.all()
    serializer_class = CommentSerializer
    permission_classes = [permissions.IsAuthenticatedOrReadOnly]

    def delete(self, request, *args, **kwargs):
        comment = Comment.objects.filter(pk=kwargs['pk'], user=self.request.user)
        if comment.exists():
            return self.destroy(request, *args, **kwargs)
        else:
            raise ValidationError('Negalima trinti svetimų komentarų!')

    def put(self, request, *args, **kwargs):
        comment = Comment.objects.filter(pk=kwargs['pk'], user=self.request.user)
        if comment.exists():
            return self.update(request, *args, **kwargs)
        else:
            raise ValidationError('Negalima koreguoti svetimų komentarų!')
```

Visiškai analogiškai, kaip ir su *PostDetail* klase. Belieka papildyti urls.py:

```python
path('comments/<int:pk>', CommentDetail.as_view()),
```

Komentarus trinsime/taisysime tiesiog pagal komentaro id.

Jeigu norime, kad pranešimuose matytųsi komentarai, modelyje *Comment* į post lauko parametrus pridėkime *related_name='comments'*, numigruokime. Serializatoriaus laukų sąrašą papildykime 'comments' lauku.

![image](https://user-images.githubusercontent.com/22573801/201176438-21cbf47b-0d09-43aa-9868-f18b9aa3d1d6.png)

Matome, kad mums duoda sąrašą komentarų id. Būdas netobulas, kadangi kurdami pranešimą turime galimybę tuo pačiu kurti ir komentarus :) reikėtų automatizuoti, kad 'comments' laukas būtų kuriamas tuščias. 

Jeigu norime matyti viską vienoje krūvoje, galime papildyti *PostSerializer* tokiu būdu:

```python
class PostSerializer(serializers.ModelSerializer):
    user = serializers.ReadOnlyField(source='user.username')
    user_id = serializers.ReadOnlyField(source='user.id')
    comments = CommentSerializer(many=True)

    class Meta:
        model = Post
        fields = ['id', 'user', 'user_id', 'title', 'body', 'comments', 'created']
```

![image](https://user-images.githubusercontent.com/22573801/201176473-ab8891a1-4e74-4e4f-8e88-dc548df61306.png)

Taip pat galime rodyti tai, ką grąžina *Comments* klasės __str__ metodas.
Tam mums reikės sukurti __str__ metodą:

```
class Comment(models.Model):
    post = models.ForeignKey(
        Post, on_delete=models.CASCADE, related_name='comments')
    user = models.ForeignKey(User, on_delete=models.CASCADE)
    body = models.CharField(max_length=1000)
    created = models.DateTimeField(auto_now_add=True)

    def __str__(self):
        return f"{self.user}:{self.body}"
```

Bei pakeisti kintamojo reikšmę Serializatoriuje taip:

```python
comments = serializers.StringRelatedField(many=True)
```

![image](https://user-images.githubusercontent.com/22573801/201176508-00419946-13c0-4ee0-b8d7-75893abc324f.png)

Tai ne visi būdai, jų yra daugiau, tačiau visų neaprėpsime:)

Pabaigai - kaip padaryti, kad rodytų komentarų skaičių? Vėl reikės koreguoti serializatorių:

```python
class PostSerializer(serializers.ModelSerializer):
    user = serializers.ReadOnlyField(source='user.username')
    user_id = serializers.ReadOnlyField(source='user.id')
    comment_count = serializers.SerializerMethodField()
    comments = serializers.StringRelatedField(many=True)

    class Meta:
        model = Post
        fields = ['id', 'user', 'user_id', 'title', 'body', 'comment_count', 'comments', 'created']

    def get_comment_count(self, obj):
        return Comment.objects.filter(post=obj).count()
```
kai norime turėti lauką, kurio rezultatą grąžina funkcija, reikia naudoti *SerializerMethodField()*. Iš jo susikuriame objektą, o žemiau metodą, kuris vadinasi atititinkamai (comment_count --> get_comment_count()). Šiuo atveju nurodėme, kad grąžintų sumą *Comment* klasėje esančių objektų, kuriuose modelio post laukas sutampa su iteruojamu Post objektu.

![image](https://user-images.githubusercontent.com/22573801/201176540-ae40c942-138c-4623-a9fd-c92d541403d2.png)


