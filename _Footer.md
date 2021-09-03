Unity Code

transform.position = Vector3.MoveTowards(transform.position, PlayerCamera.ScreenToWorldPoint(Input.mousePosition), speed * Time.deltaTime);