
### A couple of utility classes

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
                Observable.<Integer>empty() :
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

### The paging itself

```java
class PagingPresenter extends RxPresenter<View> {

    private static final int PAGE_SIZE = 20;

    private RxPager pager = new RxPager();

    @Override
    public void onCreate(Bundle savedState) {
        super.onCreate(savedState);

        restartableReplay(1,
            () -> pager.pages().<PageBundle<List<Item>>>concatMap(
                    page -> request.get(page)
                        .map(it -> new PageBundle<>(page, it))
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

### How to send page requests from `RecyclerView` easily

An utility class:

```java
public class OnScrollPaging extends RecyclerView.OnScrollListener {

    private LinearLayoutManager layoutManager;
    private RecyclerView.Adapter adapter;
    private Action0 requestNext;

    public OnScrollPaging(LinearLayoutManager layoutManager, RecyclerView.Adapter adapter, Action0 requestNext) {
        this.layoutManager = layoutManager;
        this.adapter = adapter;
        this.requestNext = requestNext;
    }

    @Override
    public void onScrolled(RecyclerView recyclerView, int dx, int dy) {
        int visibleItemCount = recyclerView.getChildCount();
        int loadedItemCount = adapter.getItemCount();
        int firstVisibleItem = layoutManager.findFirstVisibleItemPosition();

        if (loadedItemCount - firstVisibleItem - visibleItemCount < 3) {
            requestNext.call();
        }
    }
}
```

It's usage:

```java
        recyclerView.addOnScrollListener(new OnScrollPaging(layoutManager, adapter,
            () -> getPresenter().requestNext(adapter.getItemCount())));
```