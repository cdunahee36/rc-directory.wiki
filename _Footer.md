private float startPos;
 
void Start() {
    startPos = transform.position;
}
 
void OnCollisionEnter(Collision col)
{
    if (col.gameObject.name == "Wall")
    {
       transform.position = startPos;
    }
}