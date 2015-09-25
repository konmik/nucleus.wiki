
A couple of utility classes:

```java
public class RxPager {

    private final int initialPageCount;
    private final PublishSubject<Integer> requests = PublishSubject.create();
    private int requestedCount;

    public RxPager() {
        this(1);
    }

    public RxPager(int initialPageCount) {
        this.initialPageCount = initialPageCount;
    }

    public void requestNext(int page) {
        requests.onNext(page);
    }

    public Observable<Integer> pages() {
        return requests
            .concatMap(targetPage -> targetPage <= requestedCount ?
                Observable.<Integer>never() :
                Observable.range(requestedCount, targetPage - requestedCount))
            .startWith(Observable.range(0, initialPageCount))
            .doOnNext(it -> requestedCount = it + 1);
    }
}

public class PageBundle<T> {

    public final int page;
    public final T data;

    public PageBundle(int page, T data) {
        this.page = page;
        this.data = data;
    }
}
```

The paging itself:

```java
class PagingPresenter extends RxPresenter<View> {

    private static final int PAGE_SIZE = 20;

    private RxPager pager = new RxPager();

    @Override
    public void onCreate(Bundle savedState) {
        super.onCreate(savedState);

        restartableReplay(REQUEST_ID,
            () -> pager.pages().<PageBundle<List<Item>>>concatMap(
                    page -> request.get()
                        .map(it -> new PageBundle<>(page, data))
                        .observeOn(mainThread())),
            View::onAddItems,
            View::onItemsError);
    }

    void requestNext(int itemCount) {
        pager.requestNext(itemCount / PAGE_SIZE + 1);
    }
}

@RequiresPresenter(PagingPresenter.class)
public class View extends AnyNucleusView<PagingPresenter> {
    void onAddItems(PageBundle<List<Item>> page) {
        if (page.page == 0)
            adapter.clear();
        adapter.add(page.data);
    }
}
```